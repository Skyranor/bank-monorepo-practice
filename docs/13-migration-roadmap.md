## 13. Роадмап миграции

Миграция монолита — это не технический, а организационный процесс. Ошибка большинства команд — пытаться мигрировать всё сразу. Правильный подход: **Strangler Fig Pattern** — новая архитектура обволакивает монолит, забирая у него домен за доменом, пока монолит не умрёт сам.

```
Монолит (день 0)          Конец миграции
┌─────────────────┐       ┌───┐ ┌───┐ ┌───┐ ┌───┐
│ loans           │  →    │ L │ │ T │ │ C │ │ D │
│ transfers       │       └───┘ └───┘ └───┘ └───┘
│ cards           │         Независимые зоны
│ deposits        │         Монолит удалён
└─────────────────┘
```

### Этап 0 — Аудит монолита (1–2 недели)

Нельзя проектировать новую архитектуру, не зная что именно мигрируем. Задачи:

**Составить карту доменов.** Пройтись по коду и выявить логические границы. Хороший признак границы — команда, которая владеет этим кодом, и API, который он вызывает.

```
Домен          Команда          Маршруты             API-вызовы
─────────────────────────────────────────────────────────────────
Loans          team-credit      /loans/*             CoreBanking SOAP
                                /applications/*      RiskService gRPC
Transfers      team-payments    /transfers/*         PaymentGateway REST
Cards          team-cards       /cards/*             CardProcessor REST
Deposits       team-savings     /deposits/*          CoreBanking SOAP
```

**Выявить shared-зависимости.** Что используется везде и должно стать `packages/*`:

```
@bank/ui        — компоненты, которые рендерятся во всех доменах
@bank/auth      — getCurrentUser, middleware (используется во всех зонах)
@bank/analytics — трекинг событий
@bank/tsconfig  — общий TypeScript-конфиг
```

**Рассчитать blast radius** текущей архитектуры: если падает loans — сколько пользователей затронуто? Это ваша baseline-метрика. После миграции сравните.

**Артефакт этапа:** Architecture Decision Record (ADR) с выбором подхода (Multi-Zones vs Module Federation) и обоснованием.

---

### Этап 1 — Инициализация ядра (1 неделя)

Цель: запустить минимальный рабочий скелет — portal-app и первая зона.

```bash
# 1. Инициализация монорепо
mkdir bank-monorepo && cd bank-monorepo
pnpm init
corepack enable pnpm

# 2. Создаём pnpm-workspace.yaml
echo "packages:
  - 'apps/*'
  - 'packages/*'" > pnpm-workspace.yaml

# 3. Turborepo
pnpm add turbo --save-dev -w

# 4. Scaffold приложений
pnpm create next-app apps/portal-app --typescript --app --no-src-dir
pnpm create next-app apps/loans-app  --typescript --app --no-src-dir

# 5. Первые packages
mkdir -p packages/typescript-config packages/ui/src packages/auth/src
```

**Критерий готовности этапа:**
- `http://localhost:3000/loans` проксируется на loans-app (rewrite работает)
- Нет ошибок сборки: `pnpm turbo build`

---

### Этап 2 — Bank Design System (2–3 недели)

Цель: ни одна зона не пишет свои базовые компоненты — все берут из `@bank/ui`.

**Порядок разработки компонентов (от базового к сложному):**

```
1. Tokens (CSS variables)         — цвета, типографика, spacing
2. Button, Input, Select           — атомарные компоненты
3. Card, Badge, Alert              — молекулы
4. AppShell (Header + Nav)         — шаблон для всех зон
5. DataTable, Modal, Toast         — сложные компоненты
```

**Как раздаём компоненты:** через `workspace:*` + `transpilePackages` (см. секцию 10).

**Тестирование Design System:**

```bash
# Storybook для изолированной разработки компонентов
pnpm add @storybook/nextjs --save-dev -w
pnpm dlx storybook@latest init --builder webpack5

# Chromatic для visual regression (платный, но стоит своего)
# Каждый PR — скриншот-сравнение всех компонентов
pnpm add chromatic --save-dev -w
```

**Критерий готовности этапа:**
- AppShell выглядит одинаково в portal-app и loans-app
- Visual regression тест проходит в CI
- Нет inline-стилей в компонентах — только CSS variables из токенов

---

### Этап 3 — Стабилизация оркестрации (1–2 недели)

Цель: переходы между зонами плавные, ошибки изолированы.

**Graceful degradation — если зона упала:**

```typescript
// portal-app/app/layout.tsx
async function ZoneNavItem({
  href, label, healthUrl
}: { href: string; label: string; healthUrl: string }) {
  try {
    const res = await fetch(healthUrl, { next: { revalidate: 15 } });
    if (!res.ok) throw new Error('Zone unhealthy');
    return <a href={href}>{label}</a>;
  } catch {
    // ⚠️ Зона недоступна — показываем disabled состояние, не ломаем весь nav
    return (
      <span aria-disabled="true" title="Временно недоступно">
        {label}
      </span>
    );
  }
}
```

**Критерий готовности этапа:**
- If loans-app остановлен — portal-app продолжает работать
- Переход между зонами: prefetch + skeleton (время < 400ms при прогретом кэше)

---

### Этап 4 — Bank-Grade Auth (2 недели)

Цель: один пользователь — одна сессия — все зоны. Без повторных логинов.

**Порядок работ:**

1. Реализовать `@bank/auth` с `verifySessionToken`, `refreshSessionToken`, `createAuthMiddleware` (см. секцию 11).
2. Подключить middleware в **каждой зоне** — не только в portal-app:
```typescript
// apps/loans-app/middleware.ts — каждая зона сама защищает себя
import { createAuthMiddleware } from '@bank/auth/middleware';
export const middleware = createAuthMiddleware();
export const config = { matcher: ['/((?!_next/static|_next/image|favicon.ico).*)'] };
```
3. Добавить RBAC-проверки в Server Components (пример в секции 11).
4. Написать e2e тест: логин → переход portal → loans → transfers — сессия не сбрасывается.

**Критерий готовности этапа:**
- `bank-session` cookie работает во всех зонах одного домена
- Silent refresh работает: токен истёк — пользователь не замечает
- Прямой доступ к `/loans/apply` без авторизации → редирект на `/login`

---

### Этап 5 — Поочерёдная миграция доменов (4–8 недель)

Цель: перенести transfers, cards, deposits по одному, не останавливая монолит.

**Стратегия "темного запуска" (dark launch):**

```typescript
// portal-app/next.config.ts — управляем трафиком через feature flags
async rewrites() {
  const useNewTransfers = process.env.FEATURE_NEW_TRANSFERS === 'true';
  return {
    afterFiles: [
      // Переключатель: либо новая зона, либо монолит
      {
        source: '/transfers/:path*',
        destination: useNewTransfers
          ? 'https://transfers.bank-internal.com/transfers/:path*'
          : 'https://monolith.bank-internal.com/transfers/:path*',
      },
    ],
  };
}
```

**Порядок миграции доменов (от простого к сложному):**
1. `transfers-app` — переводы (REST API, нет SOAP)
2. `cards-app` — карты (понятная доменная модель)
3. `deposits-app` — вклады
4. Очищаем legacy-монолит от перенесённых доменов

**Критерий готовности этапа:**
- Монолит обслуживает только оставшиеся не-мигрированные домены
- Нагрузочный тест: 1000 RPS на portal — зоны отвечают < 200ms p95

---

### Этап 6 — CI/CD & Observability (2 недели, параллельно с этапом 5)

Цель: каждая команда деплоит свою зону независимо, не боясь задеть соседей.

**Независимые GitHub Actions** (см. секцию 12) — у каждой зоны свой workflow, триггер — изменение в `apps/<zone>/**` или `packages/**`.

**Canary deployment через Kubernetes:**

```yaml
# k8s/loans-app-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: loans-app
spec:
  replicas: 10
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 2        # Поднимаем 2 новых подп
      maxUnavailable: 0  # Не роняем старые пока новые не готовы
  template:
    spec:
      containers:
        - name: loans-app
          image: bank/loans-app:{{ .Values.image.tag }}
          readinessProbe:
            httpGet:
              path: /api/health
              port: 3001
            initialDelaySeconds: 5
            periodSeconds: 5
```

**OpenTelemetry** подключён в каждой зоне (см. секцию 16).

**Критерий завершения миграции:**
- Монолит удалён из production
- Каждая зона деплоится независимо < 10 минут
- p95 latency не деградировал по сравнению с монолитом
- On-call дежурство разделено по зонам — команда кредитов не будит команду карт

---
