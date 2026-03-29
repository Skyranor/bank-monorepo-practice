## 9. Структура монорепозитория

### Полная структура для банка

```
bank-monorepo/
├── apps/
│   ├── portal-app/              # :3000 — Gateway + Dashboard
│   │   ├── app/
│   │   │   ├── layout.tsx       # App Shell
│   │   │   ├── page.tsx         # Dashboard
│   │   │   └── (auth)/
│   │   │       ├── login/
│   │   │       └── logout/
│   │   ├── middleware.ts        # Auth guard + CSRF
│   │   ├── next.config.ts       # rewrites → zones
│   │   └── package.json
│   │
│   ├── loans-app/               # :3001 — Кредиты
│   │   ├── app/
│   │   │   ├── layout.tsx       # Наследует App Shell из @bank/ui
│   │   │   ├── page.tsx         # /loans → список продуктов
│   │   │   ├── apply/           # /loans/apply
│   │   │   └── [id]/            # /loans/:id
│   │   ├── next.config.ts       # basePath: /loans
│   │   └── package.json
│   │
│   ├── transfers-app/           # :3002 — Переводы
│   ├── cards-app/               # :3003 — Карты
│   └── deposits-app/            # :3004 — Вклады
│
├── packages/
│   ├── ui/                      # @bank/ui — Design System
│   │   ├── src/
│   │   │   ├── components/
│   │   │   │   ├── Button/
│   │   │   │   ├── Card/
│   │   │   │   ├── Input/
│   │   │   │   └── AppShell/    # Header + Navigation
│   │   │   ├── tokens/          # CSS-переменные, цвета, типографика
│   │   │   └── index.ts
│   │   └── package.json
│   │
│   ├── auth/                    # @bank/auth
│   │   ├── src/
│   │   │   ├── server.ts        # Server-side auth utils
│   │   │   ├── client.ts        # Client-side auth hooks
│   │   │   └── middleware.ts    # Reusable auth middleware
│   │   └── package.json
│   │
│   ├── api-client/              # @bank/api-client — типизированный API
│   │   ├── src/
│   │   │   ├── loans.ts
│   │   │   ├── transfers.ts
│   │   │   └── generated/      # OpenAPI codegen
│   │   └── package.json
│   │
│   ├── analytics/               # @bank/analytics
│   ├── typescript-config/       # @bank/tsconfig
│   └── eslint-config/           # @bank/eslint-config
│
├── turbo.json
├── pnpm-workspace.yaml
└── package.json
```

### packages/ui/package.json

```json
{
  "name": "@bank/ui",
  "version": "1.0.0",
  "private": true,
  "exports": {
    ".": "./src/index.ts",
    "./server": "./src/server.ts",
    "./styles": "./src/styles/globals.css"
  },
  "peerDependencies": {
    "react": "^19.0.0",
    "next": "^15.0.0"
  },
  "devDependencies": {
    "@bank/tsconfig": "workspace:*"
  }
}
```

### apps/loans-app/package.json

```json
{
  "name": "@bank/loans-app",
  "private": true,
  "dependencies": {
    "@bank/ui": "workspace:*",
    "@bank/auth": "workspace:*",
    "@bank/api-client": "workspace:*",
    "next": "^15.3.0",
    "react": "^19.0.0",
    "react-dom": "^19.0.0"
  }
}
```

---
