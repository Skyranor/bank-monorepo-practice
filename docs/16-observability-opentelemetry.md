## 16. OpenTelemetry — Distributed Tracing

### Проблема без трассировки

```
Пользователь: "Мой запрос на кредит завис на 8 секунд"

DevOps: смотрит логи portal-app → всё чисто, 12ms
Backend команда loans: смотрит логи loans-app → 11ms
BFF команда: смотрит loans-bff → 50ms
CoreBanking команда: "у нас всё ок, 7.9 секунд это норма"

Итого: 4 команды, 40 минут, найдено через случайность.
```

**С OpenTelemetry:** один `trace-id` проходит через все сервисы, Jaeger/Tempo показывает waterfall за 10 секунд.

### Как работает `traceparent`

```
W3C Trace Context стандарт (RFC):

traceparent: 00-{traceId}-{spanId}-{flags}
             │   │          │        │
             │   │          │        └─ 01 = sampled
             │   │          └─ spanId текущего сервиса
             │   └─ единый traceId через всю цепочку
             └─ версия (всегда 00)

Пример:
traceparent: 00-0af7651916cd43dd8448eb211c80319c-b7ad6b7169203331-01
```

### Инициализация OpenTelemetry в каждой зоне

```typescript
// packages/observability/src/tracer.ts
import { NodeSDK } from '@opentelemetry/sdk-node';
import { OTLPTraceExporter } from '@opentelemetry/exporter-trace-otlp-http';
import { Resource } from '@opentelemetry/resources';
import { SEMRESATTRS_SERVICE_NAME } from '@opentelemetry/semantic-conventions';
import { W3CTraceContextPropagator } from '@opentelemetry/core';
import { HttpInstrumentation } from '@opentelemetry/instrumentation-http';

export function initTracer(serviceName: string) {
  const sdk = new NodeSDK({
    resource: new Resource({
      [SEMRESATTRS_SERVICE_NAME]: serviceName,
      'bank.environment': process.env.NODE_ENV,
    }),
    traceExporter: new OTLPTraceExporter({
      url: process.env.OTEL_EXPORTER_OTLP_ENDPOINT, // http://jaeger:4318/v1/traces
    }),
    // W3C — стандарт для traceparent хедера
    textMapPropagator: new W3CTraceContextPropagator(),
    instrumentations: [
      new HttpInstrumentation({
        // Не трассируем health-check пинги
        ignoreIncomingRequestHook: (req) =>
          req.url?.includes('/health') ?? false,
      }),
    ],
  });

  sdk.start();
  return sdk;
}
```

```typescript
// apps/loans-app/instrumentation.ts  ← Next.js хук инициализации
// (файл должен лежать в корне приложения)
import { initTracer } from '@bank/observability';

export function register() {
  if (process.env.NEXT_RUNTIME === 'nodejs') {
    initTracer('loans-app');
  }
}
```

### Проброс trace-id между зонами

Ключевой момент: при переходе `portal-app → loans-app` через rewrite, Next.js **не пробрасывает** трассировочные заголовки автоматически. Нужно сделать это явно.

```typescript
// apps/portal-app/middleware.ts — пробрасываем traceparent в downstream
import { NextRequest, NextResponse } from 'next/server';
import { context, propagation, trace } from '@opentelemetry/api';
import { createAuthMiddleware } from '@bank/auth/middleware';

const authMiddleware = createAuthMiddleware();

export async function middleware(request: NextRequest) {
  // Сначала auth
  const authResponse = await authMiddleware(request);
  if (authResponse.status === 302) return authResponse;

  // Инжектируем traceparent в response headers — они уйдут в rewrite downstream
  const carrier: Record<string, string> = {};
  propagation.inject(context.active(), carrier);

  const response = NextResponse.next({
    request: {
      headers: new Headers({
        ...Object.fromEntries(request.headers.entries()),
        ...carrier, // traceparent + tracestate
      }),
    },
  });

  // Добавляем trace-id в response для дебага (только non-prod)
  if (process.env.NODE_ENV !== 'production') {
    const traceId = trace.getActiveSpan()?.spanContext().traceId;
    if (traceId) response.headers.set('X-Trace-Id', traceId);
  }

  return response;
}
```

```typescript
// apps/loans-bff/src/index.ts — читаем traceparent и продолжаем span
import { propagation, context, trace } from '@opentelemetry/api';

app.get('/api/loans', async (c) => {
  // Восстанавливаем контекст из входящего запроса
  const incomingContext = propagation.extract(context.active(), {
    traceparent: c.req.header('traceparent') ?? '',
    tracestate: c.req.header('tracestate') ?? '',
  });

  const tracer = trace.getTracer('loans-bff');

  // Создаём дочерний span — он будет виден в Jaeger как часть той же трассы
  return context.with(incomingContext, async () => {
    const span = tracer.startSpan('fetch-loans-aggregated');
    span.setAttributes({
      'user.id': c.req.header('X-User-Id') ?? 'unknown',
      'bff.operation': 'aggregate-loans',
    });

    try {
      const [coreResponse, riskResponse] = await Promise.allSettled([
        fetchCoreBankingLoans(c.req.header('X-User-Id')!),
        fetchRiskScores(c.req.header('X-User-Id')!),
      ]);
      // ... агрегация
      span.setStatus({ code: 0 }); // OK
      return c.json({ loans });
    } catch (err) {
      span.recordException(err as Error);
      span.setStatus({ code: 2, message: (err as Error).message }); // ERROR
      return c.json({ error: 'Internal error' }, 500);
    } finally {
      span.end();
    }
  });
});
```

### Что видим в Jaeger

```
Trace: 0af7651916cd43dd8448eb211c80319c    Общее время: 834ms
│
├─ portal-app: middleware                  2ms
├─ portal-app: rewrite → loans-app        8ms
│
├─ loans-app: GET /loans (RSC)            820ms
│   ├─ loans-bff: fetch-loans-aggregated  818ms
│   │   ├─ core-banking: SOAP request     790ms  ← 🔴 вот виновник!
│   │   └─ risk-service: GET /scores      45ms
│   └─ loans-app: render LoansList        2ms
```

### Структура пакета observability

```
packages/
└── observability/              # @bank/observability
    ├── src/
    │   ├── tracer.ts           # initTracer()
    │   ├── middleware.ts       # traceparent inject для Next.js
    │   └── spans.ts            # хелперы: withSpan(), recordError()
    └── package.json
```

```typescript
// packages/observability/src/spans.ts
// Удобный хелпер, чтобы не писать try/finally везде
import { trace, context, SpanStatusCode } from '@opentelemetry/api';

export async function withSpan<T>(
  name: string,
  attributes: Record<string, string | number>,
  fn: () => Promise<T>
): Promise<T> {
  const tracer = trace.getTracer('@bank/observability');
  const span = tracer.startSpan(name, { attributes });

  return context.with(trace.setSpan(context.active(), span), async () => {
    try {
      const result = await fn();
      span.setStatus({ code: SpanStatusCode.OK });
      return result;
    } catch (err) {
      span.recordException(err as Error);
      span.setStatus({ code: SpanStatusCode.ERROR, message: (err as Error).message });
      throw err;
    } finally {
      span.end();
    }
  });
}
```

```typescript
// Использование в любой зоне:
import { withSpan } from '@bank/observability';

const loans = await withSpan(
  'fetch-user-loans',
  { 'user.id': userId, 'zone': 'loans' },
  () => fetch(`${process.env.LOANS_BFF_URL}/api/loans`, { ... })
);
```

---
