## 4. Подход 2 — Module Federation

**Webpack Module Federation** (или Rspack MF, который в 10x быстрее) позволяет загружать чужой JS-код в runtime в одном SPA.

### Как это работает

```
┌──────────────────────────────────────────────────────┐
│                     Shell App (Host)                 │
│  ┌────────────┐  ┌────────────┐  ┌────────────────┐ │
│  │  LoansModule│  │  TransfersM│  │    CardsModule  │ │
│  │  (remote)  │  │  (remote)  │  │    (remote)     │ │
│  │  cdn.com/  │  │  cdn.com/  │  │    cdn.com/     │ │
│  │  loans/    │  │  transfers/│  │    cards/       │ │
│  │  remote.js │  │  remote.js │  │    remote.js    │ │
│  └────────────┘  └────────────┘  └────────────────┘ │
│                                                      │
│  Shared: { react: "singleton", react-dom: singleton }│
└──────────────────────────────────────────────────────┘
```

### rspack.config.ts — Host (Shell)

```typescript
import { ModuleFederationPlugin } from '@module-federation/enhanced/rspack';

export default {
  plugins: [
    new ModuleFederationPlugin({
      name: 'shell',
      remotes: {
        loans: 'loans@https://cdn.bank.com/loans/remoteEntry.js',
        transfers: 'transfers@https://cdn.bank.com/transfers/remoteEntry.js',
      },
      shared: {
        react: { singleton: true, requiredVersion: '^19.0.0' },
        'react-dom': { singleton: true, requiredVersion: '^19.0.0' },
        '@bank/ui': { singleton: true },
      },
    }),
  ],
};
```

### rspack.config.ts — Remote (loans)

```typescript
import { ModuleFederationPlugin } from '@module-federation/enhanced/rspack';

export default {
  plugins: [
    new ModuleFederationPlugin({
      name: 'loans',
      filename: 'remoteEntry.js',
      exposes: {
        './LoanApplication': './src/features/LoanApplication',
        './LoanDashboard': './src/features/LoanDashboard',
      },
      shared: {
        react: { singleton: true },
        'react-dom': { singleton: true },
      },
    }),
  ],
};
```

### Загрузка remote-компонента в Host

```typescript
// Динамический импорт remote-модуля
import React, { Suspense } from 'react';

const LoanApplication = React.lazy(
  () => import('loans/LoanApplication')
);

export default function Page() {
  return (
    <Suspense fallback={<BankSkeleton />}>
      <LoanApplication />
    </Suspense>
  );
}
```

### ✅ Плюсы Module Federation

- **Настоящая SPA-навигация** — переходы между модулями без page reload.
- **Shared State** — один React Context / Zustand store на весь shell.
- **Shared Dependencies** — React грузится один раз (экономия бандла).

### ❌ Минусы Module Federation (критично для банка)

- **Version Hell.** Если loans требует React 19.1, а shell на 19.0 — runtime crash.
- **Нет нативного SSR.** Module Federation + RSC — очень сложная интеграция (MF 2.0 пытается, но нестабильно в 2026).
- **Blast Radius через shared dependencies.** Баг в shared `@bank/ui` v2.1 — падают все remote.
- **Security:** Загрузка чужого JS в runtime — потенциальная XSS-атака при компрометации CDN. Нужен Subresource Integrity (SRI).
- **Сложность отладки.** "В моей зоне всё работает" × 15 команд = 15 разных `remoteEntry.js`.

### Когда выбирать Module Federation в банке?

Когда **SPA-переходы критичны** (например, wizard из 10 шагов, который пересекает несколько бизнес-доменов), и команды **договорились о жёстком версионировании** shared-зависимостей.

---
