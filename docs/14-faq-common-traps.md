## 14. FAQ / Частые ловушки

### ❓ Как передать данные пользователя из portal-app в loans-app?

```
❌ Неправильно: window.bankUser = user — зоны не шарят JS runtime
❌ Неправильно: localStorage — нельзя между разными origins
✅ Правильно: HttpOnly cookie — доступна всем зонам на одном домене
✅ Правильно: URL params — ?userId=123 (для не-чувствительных данных)
✅ Правильно: loans-app сам читает cookie и верифицирует токен
```

### ❓ Можно ли использовать next/link между зонами?

```
❌ Нет. next/link работает только в рамках одного Next.js приложения.
✅ Используй обычный <a href="/loans"> для межзонной навигации.
```

### ❓ Как избежать дублирования React в бандле?

```
Multi-Zones: React грузится в каждой зоне отдельно — это нормально.
Браузер кэширует ресурсы. /portal-static/react.js и /loans-static/react.js
— разные URL, разные кэши. Это цена изоляции.

Если дублирование критично → Module Federation с shared: { react: singleton }
```

### ❓ Что делать, если loans-app упал?

```typescript
// portal-app/app/layout.tsx — graceful degradation
async function LoansNavItem() {
  try {
    const res = await fetch('https://loans.bank-internal.com/health', {
      next: { revalidate: 10 },
    });
    if (!res.ok) throw new Error();
    return <a href="/loans">Кредиты</a>;
  } catch {
    // Зона недоступна — скрываем пункт меню
    return null;
  }
}
```

### ❓ Как дебажить rewrites локально?

```bash
# Убедись что все приложения запущены
pnpm turbo dev
# portal-app → :3000
# loans-app  → :3001
# После этого http://localhost:3000/loans должен проксироваться на :3001
```

### ❓ Версионирование @bank/ui — как не сломать все зоны?

В pnpm workspace `"workspace:*"` всегда берёт текущую версию пакета из монорепо — симлинк, а не копия. Версионных конфликтов между зонами нет: все используют один и тот же исходник из `packages/ui/src/`.

Главная опасность — **визуальная регрессия**: кто-то поменял кнопку в `@bank/ui`, и она сломалась в 5 зонах одновременно.

```yaml
# .github/workflows/ui-regression.yml
# Запускается при любом изменении в packages/ui/**
name: Design System Regression

on:
  pull_request:
    paths: ['packages/ui/**']

jobs:
  visual-test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: pnpm install --frozen-lockfile
      - run: pnpm turbo build --filter=@bank/ui
      # Chromatic прогоняет скриншоты всех Storybook-историй
      - run: pnpm chromatic --project-token=${{ secrets.CHROMATIC_TOKEN }}
        env:
          # Блокируем мерж при visual diff
          CHROMATIC_EXIT_ONCE_UPLOADED: false
```

### ❓ Как настроить environment variables для каждой зоны?

Переменные окружения в монорепо — тонкая тема. Правила:

```
Правило 1: NEXT_PUBLIC_* попадает в браузерный бандл — не кладём туда секреты
Правило 2: Серверные переменные (без NEXT_PUBLIC_) доступны только в RSC и Server Actions
Правило 3: В Turborepo объявляем переменные в turbo.json, иначе кэш будет невалидным
```

```json
// turbo.json — объявляем ВСЕ env-переменные, влияющие на сборку
{
  "$schema": "https://turbo.build/schema.json",
  "tasks": {
    "build": {
      "dependsOn": ["^build"],
      "outputs": [".next/**", "!.next/cache/**"],
      "env": [
        "NODE_ENV",
        "JWT_SECRET",
        "AUTH_SERVICE_URL",
        "NEXT_PUBLIC_APP_URL",
        "NEXT_PUBLIC_LOANS_STATIC",
        "LOANS_BFF_URL",
        "BFF_INTERNAL_SECRET"
      ]
    }
  }
}
```

```bash
# apps/loans-app/.env.local (локально, не коммитим в git)
JWT_SECRET=supersecret-dev-only
AUTH_SERVICE_URL=http://localhost:4000
LOANS_BFF_URL=http://localhost:4001
BFF_INTERNAL_SECRET=internal-dev-token
NEXT_PUBLIC_APP_URL=http://localhost:3000

# В production — через Kubernetes Secrets или Vault
```

### ❓ Как писать e2e тесты для Multi-Zones?

Стандартный Playwright не знает про зоны — с его точки зрения это обычный сайт. Это плюс.

```typescript
// e2e/cross-zone-flow.spec.ts
import { test, expect } from '@playwright/test';

// Тестируем полный пользовательский путь через зоны
test('авторизованный пользователь переходит из дашборда в кредиты', async ({ page }) => {
  // Логин через portal-app
  await page.goto('http://localhost:3000/login');
  await page.fill('[name="username"]', 'test@bank.com');
  await page.fill('[name="password"]', 'password');
  await page.click('button[type="submit"]');

  // Ждём редиректа на дашборд
  await expect(page).toHaveURL('http://localhost:3000/');
  await expect(page.locator('h1')).toContainText('Обзор счетов');

  // Переход в зону кредитов — полный page reload (это ожидаемо)
  await page.click('a[href="/loans"]');
  await expect(page).toHaveURL('http://localhost:3000/loans');

  // Проверяем что App Shell отрендерился (Nav с активным пунктом)
  await expect(page.locator('nav a[aria-current="page"]')).toContainText('Кредиты');

  // Сессия сохранилась — пользователь не вылетел
  await expect(page.locator('.bank-user-menu__name')).toBeVisible();
});

test('неавторизованный пользователь редиректится на login', async ({ page }) => {
  await page.goto('http://localhost:3000/loans/apply');
  await expect(page).toHaveURL(/\/login\?from=%2Floans%2Fapply/);
});
```

```json
// playwright.config.ts — запускаем ВСЕ зоны перед тестами
{
  "webServer": [
    { "command": "pnpm turbo dev --filter=portal-app", "port": 3000 },
    { "command": "pnpm turbo dev --filter=loans-app", "port": 3001 },
    { "command": "pnpm turbo dev --filter=transfers-app", "port": 3002 }
  ]
}
```

### ❓ TypeScript не видит типы из @bank/ui — что делать?

Три самые частые причины:

```bash
# Причина 1: package.json в @bank/ui не объявил exports
# Проверь что в packages/ui/package.json есть:
# "exports": { ".": "./src/index.ts", "./styles": "./src/styles/globals.css" }

# Причина 2: tsconfig.json в зоне не наследует общий конфиг
# Должно быть: "extends": "@bank/tsconfig/nextjs.json"

# Причина 3: transpilePackages не добавлен в next.config.ts зоны
# Next.js не компилирует TypeScript из node_modules без этого параметра

# Диагностика:
pnpm turbo type-check --filter=loans-app 2>&1 | head -50
```

Если после этих проверок ошибки остаются — скорее всего проблема в `moduleResolution`. Убедись что в `base.json` стоит `"moduleResolution": "Bundler"` (для Next.js 15), а не `"Node"` или `"Node16"`

---
