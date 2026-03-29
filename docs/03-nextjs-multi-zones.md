## 3. Подход 1 — Multi-Zones (Next.js)

**Это наш основной подход в банке.** Каждая команда — отдельное Next.js приложение. Gateway проксирует запросы через `rewrites`.

### Как это работает

```
Browser: https://bank.com/loans/apply
                  │
         ┌────────▼────────┐
         │   portal-app    │  ← Gateway (entrypoint)
         │   :3000         │    next.config.ts: rewrites
         └────────┬────────┘
                  │ proxy /loans/* → loans-app:3001
         ┌────────▼────────┐
         │   loans-app     │  ← Автономная Next.js зона
         │   :3001         │    basePath: /loans
         └─────────────────┘
```

### Пример структуры монорепозитория

```
bank-monorepo/
├── apps/
│   ├── portal-app/          # Gateway + главный дашборд
│   │   ├── app/
│   │   │   ├── layout.tsx   # App Shell (Header, Nav)
│   │   │   └── page.tsx     # Dashboard
│   │   └── next.config.ts   # rewrites → зоны
│   │
│   ├── loans-app/           # Зона кредитования
│   │   ├── app/
│   │   │   └── page.tsx
│   │   └── next.config.ts   # basePath: /loans
│   │
│   ├── transfers-app/       # Зона переводов
│   └── cards-app/           # Зона карт
│
├── packages/
│   ├── ui/                  # @bank/ui — Design System
│   ├── auth/                # @bank/auth — shared auth utils
│   ├── analytics/           # @bank/analytics
│   ├── typescript-config/   # @bank/tsconfig
│   └── eslint-config/       # @bank/eslint-config
│
├── turbo.json
└── pnpm-workspace.yaml
```

### portal-app/next.config.ts — Gateway

```typescript
import type { NextConfig } from 'next';

const nextConfig: NextConfig = {
  // Компилируем shared packages из workspace
  transpilePackages: ['@bank/ui', '@bank/auth', '@bank/analytics'],

  async rewrites() {
    return {
      // Правила проксирования ПОСЛЕ локальных страниц
      afterFiles: [
        // Зона: Кредиты
        {
          source: '/loans/:path*',
          destination:
            process.env.NODE_ENV === 'development'
              ? 'http://localhost:3001/loans/:path*'
              : 'https://loans.bank-internal.com/loans/:path*',
        },
        // Зона: Переводы
        {
          source: '/transfers/:path*',
          destination:
            process.env.NODE_ENV === 'development'
              ? 'http://localhost:3002/transfers/:path*'
              : 'https://transfers.bank-internal.com/transfers/:path*',
        },
        // Зона: Карты
        {
          source: '/cards/:path*',
          destination:
            process.env.NODE_ENV === 'development'
              ? 'http://localhost:3003/cards/:path*'
              : 'https://cards.bank-internal.com/cards/:path*',
        },
        // Статика зон (JS/CSS бандлы)
        {
          source: '/loans-static/:path*',
          destination:
            process.env.NODE_ENV === 'development'
              ? 'http://localhost:3001/loans-static/:path*'
              : 'https://loans.bank-internal.com/loans-static/:path*',
        },
      ],
    };
  },
};

export default nextConfig;
```

### loans-app/next.config.ts — Автономная зона

```typescript
import type { NextConfig } from 'next';

const nextConfig: NextConfig = {
  // ⚠️ ОБЯЗАТЕЛЬНО: уникальный basePath для маршрутизации
  basePath: '/loans',

  // ⚠️ ОБЯЗАТЕЛЬНО: уникальный assetPrefix, чтобы статика не конфликтовала
  // в браузере с portal-app и другими зонами
  assetPrefix: '/loans-static',

  transpilePackages: ['@bank/ui', '@bank/auth'],
};

export default nextConfig;
```

### turbo.json — Параллельная сборка

```json
{
  "$schema": "https://turbo.build/schema.json",
  "tasks": {
    "build": {
      "dependsOn": ["^build"],
      "outputs": [".next/**", "!.next/cache/**"],
      "env": ["NODE_ENV", "NEXT_PUBLIC_API_URL"]
    },
    "dev": {
      "cache": false,
      "persistent": true
    },
    "lint": {
      "dependsOn": ["^build"]
    },
    "type-check": {
      "dependsOn": ["^build"]
    }
  }
}
```

### pnpm-workspace.yaml

```yaml
packages:
  - 'apps/*'
  - 'packages/*'
```

### Запуск всего монорепозитория локально

```bash
# Все приложения параллельно
pnpm turbo dev

# Только нужная зона
pnpm turbo dev --filter=loans-app

# Сборка только изменённого (используется кэш Turborepo)
pnpm turbo build --filter=...[HEAD^1]
```

### ✅ Плюсы Multi-Zones

- **Полная изоляция runtime:** Каждое приложение — отдельный Node.js процесс. Утечка памяти в loans не трогает portal.
- **SSR / RSC из коробки:** React Server Components, streaming — всё работает нативно.
- **SEO:** Нет проблем — server-side рендеринг без компромиссов.
- **Никакого shared JS runtime:** Нет версионных конфликтов React между зонами.
- **Простота:** Нет Webpack-плагинов и магии — только HTTP rewrites.

### ❌ Минусы Multi-Zones

- **Full-page reload при смене зоны.** При переходе `/dashboard` → `/loans` браузер делает полный переход (не SPA-навигацию). Это ограничение архитектуры.
- **Дублирование бандла.** React + Next.js runtime загружается в каждой зоне отдельно.
- **Shared state невозможен через JS.** Для общих данных — URL params, cookies или BroadcastChannel.

---
