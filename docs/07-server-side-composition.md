## 7. Подход 5 — Server-Side Composition (Edge)

Самый продвинутый подход 2025-2026. Сборка страниц происходит на уровне Edge/CDN ещё до того, как HTML дойдёт до браузера.

```
Request: GET /dashboard
          │
  ┌───────▼────────────────────────────────────────┐
  │        Edge Function (Vercel / Cloudflare)      │
  │                                                 │
  │  Параллельно запрашивает фрагменты:             │
  │  ┌──────────┐ ┌──────────┐ ┌───────────────┐   │
  │  │ Header   │ │ Balances │ │   Loans       │   │
  │  │ Fragment │ │ Fragment │ │   Fragment    │   │
  │  │ :8001    │ │ :8002    │ │   :8003       │   │
  │  └──────────┘ └──────────┘ └───────────────┘   │
  │                   │                             │
  │         Собирает в единый HTML                  │
  └───────────────────▼─────────────────────────────┘
                      │
               Browser получает
               готовый HTML
```

### Edge Composition через Next.js Middleware

```typescript
// apps/portal-app/middleware.ts
import { NextRequest, NextResponse } from 'next/server';

export async function middleware(request: NextRequest) {
  if (request.nextUrl.pathname === '/dashboard') {
    // Параллельно запрашиваем фрагменты от разных сервисов
    const [headerHtml, balancesHtml, loansHtml] = await Promise.all([
      fetch('https://header-service.bank-internal.com/fragment').then(r => r.text()),
      fetch('https://balances-service.bank-internal.com/fragment').then(r => r.text()),
      fetch('https://loans-service.bank-internal.com/fragment').then(r => r.text()),
    ]);

    const composedHtml = `
      <!DOCTYPE html>
      <html>
        <body>
          ${headerHtml}
          <main>
            ${balancesHtml}
            ${loansHtml}
          </main>
        </body>
      </html>
    `;

    return new NextResponse(composedHtml, {
      headers: { 'Content-Type': 'text/html' },
    });
  }
}
```

### Или через специализированный инструмент — Tailor / Podium / Ara Framework

```javascript
// Podium (Node.js SSI-фреймворк для MFE)
const podium = new Podium({ name: 'dashboard' });

const loansComponent = podium.client.register({
  name: 'loans',
  uri: 'https://loans-service.bank-internal.com/manifest.json',
});

app.get('/dashboard', async (req, res) => {
  const loans = await loansComponent.fetch(incoming);
  res.podiumSend(`
    <section>${loans}</section>
  `);
});
```

### ✅ Плюсы Server-Side Composition

- **Лучший TTFB** — браузер получает единый HTML, не делает 10 запросов.
- **Команды полностью независимы** — каждая сторит свой HTML-фрагмент.
- **SEO из коробки.**
- **Нет JS-runtime shared** — нет version conflicts.

### ❌ Минусы

- **Сложная инфраструктура** — нужен edge layer с оркестрацией.
- **Слабая интерактивность между фрагментами** — shared state возможен только через URL или cookies.
- **Latency** — параллельные запросы к фрагментам добавляют задержку.

---
