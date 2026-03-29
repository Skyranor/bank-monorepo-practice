## 10. Bank Design System

### App Shell — единый Header для всех зон

```typescript
// packages/ui/src/components/AppShell/AppShell.tsx
import React from 'react';
import { BankNav } from './BankNav';
import { UserMenu } from './UserMenu';

interface AppShellProps {
  children: React.ReactNode;
  activeZone?: 'dashboard' | 'loans' | 'transfers' | 'cards' | 'deposits';
}

// Это Server Component — не нужен 'use client'
export async function AppShell({ children, activeZone }: AppShellProps) {
  return (
    <div className="bank-shell">
      <header className="bank-shell__header">
        <a href="/" className="bank-shell__logo" aria-label="Главная">
          <BankLogo />
        </a>
        <BankNav activeZone={activeZone} />
        <UserMenu />
      </header>
      <main className="bank-shell__content">
        {children}
      </main>
    </div>
  );
}
```

```typescript
// packages/ui/src/components/AppShell/BankNav.tsx
'use client';
import { usePathname } from 'next/navigation';

const NAV_ITEMS = [
  { href: '/', label: 'Обзор', zone: 'dashboard' },
  { href: '/loans', label: 'Кредиты', zone: 'loans' },
  { href: '/transfers', label: 'Переводы', zone: 'transfers' },
  { href: '/cards', label: 'Карты', zone: 'cards' },
  { href: '/deposits', label: 'Вклады', zone: 'deposits' },
] as const;

export function BankNav({ activeZone }: { activeZone?: string }) {
  const pathname = usePathname();

  return (
    <nav aria-label="Основная навигация">
      <ul role="list">
        {NAV_ITEMS.map((item) => (
          <li key={item.href}>
            <a
              href={item.href}  // ← Обычный <a>, не <Link>!
              aria-current={activeZone === item.zone ? 'page' : undefined}
              className={activeZone === item.zone ? 'nav-item nav-item--active' : 'nav-item'}
            >
              {item.label}
            </a>
          </li>
        ))}
      </ul>
    </nav>
  );
}
```

> **Почему `<a>` вместо `<Link>`?**  
> `next/link` делает client-side навигацию **в рамках одного Next.js приложения**. При переходе между зонами (portal → loans) нужен полный `<a href>`, иначе Next.js попытается загрузить `/loans` через свой router, не найдёт страницу и упадёт.

### Design Tokens

```css
/* packages/ui/src/styles/tokens.css */
:root {
  /* Цвета бренда */
  --bank-color-primary: #003087;
  --bank-color-primary-hover: #00256b;
  --bank-color-accent: #ffd700;
  --bank-color-danger: #d32f2f;
  --bank-color-success: #2e7d32;
  --bank-color-skeleton-base: #e0e0e0;
  --bank-color-skeleton-shine: #f5f5f5;

  /* Типографика */
  --bank-font-sans: 'Helvetica Neue', Arial, sans-serif;
  --bank-font-mono: 'Roboto Mono', monospace;

  /* Spacing */
  --bank-space-xs: 4px;
  --bank-space-sm: 8px;
  --bank-space-md: 16px;
  --bank-space-lg: 24px;
  --bank-space-xl: 32px;

  /* Радиусы */
  --bank-radius-sm: 4px;
  --bank-radius-md: 8px;
  --bank-radius-lg: 12px;

  /* Тени */
  --bank-shadow-card: 0 2px 8px rgba(0, 0, 0, 0.12);
  --bank-shadow-modal: 0 8px 32px rgba(0, 0, 0, 0.24);
}
```

### Как Design System физически попадает в зоны

Это самый частый вопрос у новых инженеров. Механизм — **не npm registry**, а прямая компиляция из исходников через `workspace:*`.

```
packages/ui/src/          ← исходники TypeScript/CSS
      │
      │  pnpm workspace protocol — НЕ публикуется в npm
      │  зоны ссылаются напрямую на исходники
      ▼
apps/loans-app/node_modules/@bank/ui  →  симлинк на packages/ui/
      │
      │  Next.js компилирует исходники @bank/ui
      │  вместе с исходниками loans-app
      ▼
.next/static/chunks/...  ← единый скомпилированный бандл зоны
```

**Шаг 1 — `packages/typescript-config/base.json`:** общий tsconfig для всего монорепо

```json
{
  "$schema": "https://json.schemastore.org/tsconfig",
  "compilerOptions": {
    "target": "ES2022",
    "lib": ["ES2022", "DOM", "DOM.Iterable"],
    "module": "ESNext",
    "moduleResolution": "Bundler",
    "jsx": "preserve",
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "exactOptionalPropertyTypes": true,
    "skipLibCheck": true,
    "incremental": true
  }
}
```

```json
// packages/typescript-config/nextjs.json — для Next.js приложений
{
  "$schema": "https://json.schemastore.org/tsconfig",
  "extends": "./base.json",
  "compilerOptions": {
    "plugins": [{ "name": "next" }],
    "paths": { "@/*": ["./*"] }
  },
  "include": ["next-env.d.ts", "**/*.ts", "**/*.tsx", ".next/types/**/*.ts"],
  "exclude": ["node_modules"]
}
```

**Шаг 2 — `tsconfig.json` в каждой зоне** расширяет общий:

```json
// apps/loans-app/tsconfig.json
{
  "extends": "@bank/tsconfig/nextjs.json",
  "compilerOptions": {
    "baseUrl": "."
  }
}
```

**Шаг 3 — `transpilePackages`** — ключевой параметр в `next.config.ts`:

```typescript
// apps/loans-app/next.config.ts
const nextConfig: NextConfig = {
  basePath: '/loans',
  assetPrefix: '/loans-static',
  output: 'standalone',

  // ⚠️ БЕЗ ЭТОГО Next.js не компилирует TypeScript из node_modules
  // и бросит "You may need an appropriate loader" или SyntaxError
  transpilePackages: [
    '@bank/ui',        // Design System — компоненты + стили
    '@bank/auth',      // Auth utils (содержит server/client код)
    '@bank/analytics',
  ],
};
```

**Шаг 4 — CSS токены подключаются в `layout.tsx` каждой зоны:**

```typescript
// apps/loans-app/app/layout.tsx
import '@bank/ui/styles';     // ← CSS с токенами — подключаем один раз
import { AppShell } from '@bank/ui';
import type { Metadata } from 'next';

export const metadata: Metadata = { title: 'Кредиты — Банк' };

export default function LoansLayout({ children }: { children: React.ReactNode }) {
  return (
    <html lang="ru">
      <body>
        <AppShell activeZone="loans">
          {children}
        </AppShell>
      </body>
    </html>
  );
}
```

> **Итог:** CSS-переменные из `tokens.css` инжектируются в `<html>` каждой зоны через `layout.tsx`. Компоненты компилируются из TypeScript-исходников вместе с кодом зоны. Никакого отдельного npm-publish не нужно — `workspace:*` + `transpilePackages` делают всё автоматически.

### UserMenu — Server Component с данными пользователя

```typescript
// packages/ui/src/components/AppShell/UserMenu.tsx
import { getCurrentUser } from '@bank/auth/server';

// Server Component — тянем пользователя напрямую из cookies, без пропсов
export async function UserMenu() {
  const user = await getCurrentUser();

  if (!user) {
    return <a href="/login" className="bank-user-menu__login">Войти</a>;
  }

  return (
    <div className="bank-user-menu">
      <span className="bank-user-menu__name">{user.name}</span>
      <a href="/logout" className="bank-user-menu__logout">Выйти</a>
    </div>
  );
}
```

---
