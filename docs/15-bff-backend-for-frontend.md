## 15. BFF — Backend-for-Frontend

### Почему прямой fetch из Server Component — это упрощение

В учебных примерах удобно писать:

```typescript
const loans = await fetch(`${process.env.LOANS_API_URL}/api/loans`);
```

В реальном корпоративном банке за этим URL скрывается одно из:

- **CoreBanking (Temenos, Flexcube)** — SOAP/XML, схема из 150 полей, из которых фронту нужно 7.
- **Несколько legacy-микросервисов** — нужно 3 запроса, чтобы собрать один экран.
- **gRPC-эндпоинт** — Next.js не умеет в gRPC из коробки.
- **Медленный агрегат** — 800ms на ответ, который нельзя кэшировать на CDN, потому что он персональный.

Все эти проблемы решает **BFF (Backend-for-Frontend)** — отдельный сервис-прослойка, который агрегирует, нормализует и версионирует API специально под нужды конкретного фронта.

### Архитектура с BFF

```
Browser / Next.js RSC
        │
        │  HTTP/JSON (чистый, нормализованный контракт)
        ▼
┌───────────────────────┐
│   loans-bff           │  ← Hono на Node.js / Edge
│   (apps/loans-bff)    │    Знает только про /loans UI
└───────┬───────────────┘
        │
   ┌────┴────────────────────────────────┐
   │                                     │
   ▼                                     ▼
SOAP: CoreBanking XML          gRPC: RiskService
"дай все кредиты юзера"        "дай скоринг"
(150 полей)                    (10 полей)
        │                             │
        └──────────────┬──────────────┘
                       │ агрегация + маппинг
                       ▼
             { id, amount, status,    ← 7 полей, которые
               rate, nextPayment,        нужны UI
               riskScore, term }
```

### Реализация BFF на Hono

**Почему Hono, а не NestJS?**
- Hono запускается на Edge Runtime (Cloudflare Workers, Vercel Edge) — latency минимальна.
- Весит ~15kb. NestJS с декораторами — это 3–5mb cold start.
- Для оркестрации HTTP-запросов NestJS избыточен. Для сложной бизнес-логики с БД — NestJS уместнее.

```typescript
// apps/loans-bff/src/index.ts
import { Hono } from 'hono';
import { cors } from 'hono/cors';
import { logger } from 'hono/logger';
import { parseStringPromise } from 'xml2js'; // SOAP → JSON

const app = new Hono();

app.use('*', logger());
app.use('*', cors({ origin: process.env.ALLOWED_ORIGINS!.split(',') }));

// ─── Middleware: проверяем внутренний токен от Next.js ───────────────────────
app.use('*', async (c, next) => {
  const token = c.req.header('X-Internal-Token');
  if (token !== process.env.BFF_INTERNAL_SECRET) {
    return c.json({ error: 'Unauthorized' }, 401);
  }
  await next();
});

// ─── GET /api/loans — агрегация из CoreBanking + RiskService ────────────────
app.get('/api/loans', async (c) => {
  const userId = c.req.header('X-User-Id');
  if (!userId) return c.json({ error: 'Missing user id' }, 400);

  // Параллельно: SOAP-запрос + gRPC (через HTTP/JSON gateway)
  const [coreResponse, riskResponse] = await Promise.allSettled([
    fetchCoreBankingLoans(userId),
    fetchRiskScores(userId),
  ]);

  // CoreBanking вернул XML — парсим
  const rawLoans =
    coreResponse.status === 'fulfilled'
      ? await parseCoreBankingXML(coreResponse.value)
      : [];

  const riskMap =
    riskResponse.status === 'fulfilled'
      ? riskResponse.value
      : {};

  // Нормализуем: 150 полей → 7 нужных фронту
  const loans = rawLoans.map((raw) => ({
    id: raw.LoanAccountNumber,
    amount: Number(raw.PrincipalAmount),
    currency: raw.CurrencyCode ?? 'RUB',
    status: mapLoanStatus(raw.LoanStatus), // "ACTV" → "active"
    rate: Number(raw.InterestRate),
    nextPayment: raw.NextPaymentDate,
    term: Number(raw.RemainingTermMonths),
    riskScore: riskMap[raw.LoanAccountNumber] ?? null,
  }));

  return c.json({ loans });
});

// ─── Helpers ─────────────────────────────────────────────────────────────────

async function fetchCoreBankingLoans(userId: string): Promise<string> {
  // CoreBanking принимает SOAP
  const soapBody = `
    <soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/">
      <soapenv:Body>
        <GetCustomerLoans>
          <CustomerId>${userId}</CustomerId>
        </GetCustomerLoans>
      </soapenv:Body>
    </soapenv:Envelope>
  `;
  const res = await fetch(process.env.CORE_BANKING_URL!, {
    method: 'POST',
    headers: { 'Content-Type': 'text/xml', SOAPAction: 'GetCustomerLoans' },
    body: soapBody,
  });
  return res.text();
}

async function parseCoreBankingXML(xml: string) {
  const parsed = await parseStringPromise(xml, { explicitArray: false });
  const loans = parsed?.['soapenv:Envelope']?.['soapenv:Body']
    ?.GetCustomerLoansResponse?.Loans?.Loan;
  // CoreBanking возвращает объект если один кредит, массив если несколько
  return Array.isArray(loans) ? loans : loans ? [loans] : [];
}

async function fetchRiskScores(userId: string): Promise<Record<string, number>> {
  // RiskService умеет REST/JSON
  const res = await fetch(`${process.env.RISK_SERVICE_URL}/scores/${userId}`, {
    headers: { Authorization: `Bearer ${process.env.RISK_SERVICE_KEY}` },
  });
  const data = await res.json();
  return Object.fromEntries(data.scores.map((s: any) => [s.loanId, s.score]));
}

function mapLoanStatus(raw: string): 'active' | 'closed' | 'overdue' | 'pending' {
  const map: Record<string, 'active' | 'closed' | 'overdue' | 'pending'> = {
    ACTV: 'active',
    CLSD: 'closed',
    OVRD: 'overdue',
    PEND: 'pending',
  };
  return map[raw] ?? 'active';
}

export default app;
```

### Server Component теперь вызывает BFF, а не CoreBanking напрямую

```typescript
// apps/loans-app/app/page.tsx
import { getCurrentUser } from '@bank/auth/server';

export default async function LoansPage() {
  const user = await getCurrentUser();

  // ✅ Чистый контракт — фронт не знает про SOAP/gRPC
  // ✅ X-Internal-Token — BFF не доступен извне
  const res = await fetch(`${process.env.LOANS_BFF_URL}/api/loans`, {
    headers: {
      'X-User-Id': user!.id,
      'X-Internal-Token': process.env.BFF_INTERNAL_SECRET!,
    },
    next: { revalidate: 30 },
  });

  const { loans } = await res.json();
  return <LoansList loans={loans} />;
}
```

### Где живёт BFF в монорепозитории

```
apps/
├── portal-app/       # Next.js gateway
├── loans-app/        # Next.js zone
├── loans-bff/        # ← Hono BFF для loans-зоны
│   ├── src/
│   │   ├── index.ts
│   │   ├── routes/
│   │   │   ├── loans.ts
│   │   │   └── payments.ts
│   │   └── adapters/
│   │       ├── core-banking.ts   # SOAP-клиент
│   │       └── risk-service.ts   # gRPC/REST клиент
│   └── package.json
```

> **Принцип:** Один BFF — одна зона. `loans-bff` знает только про loans UI. Не создавай один "API Gateway BFF" на весь банк — это новый монолит.

### BFF vs API Gateway — разница

| | API Gateway | BFF |
|---|---|---|
| **Кто управляет** | Platform/DevOps команда | Frontend команда зоны |
| **Задача** | Роутинг, auth, rate limiting | Агрегация + нормализация для конкретного UI |
| **Знает про UI** | Нет | Да |
| **Количество** | Один на банк | Один на зону/продукт |

---
