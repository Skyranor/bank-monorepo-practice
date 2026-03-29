## 11. Auth & Security (Bank-Grade)

### Принципы

```
1. Токены НИКОГДА не хранятся в localStorage — только HttpOnly cookies
2. CSRF защита на всех мутациях
3. Silent token refresh в Server Component / Middleware
4. Авторизационная логика — только в Server Components / Server Actions
```

### Middleware — единый auth guard

```typescript
// packages/auth/src/middleware.ts
import { NextRequest, NextResponse } from 'next/server';

const PUBLIC_PATHS = ['/login', '/forgot-password', '/_next', '/favicon.ico'];

export function createAuthMiddleware() {
  return async function authMiddleware(request: NextRequest) {
    const { pathname } = request.nextUrl;

    // Пропускаем публичные пути
    if (PUBLIC_PATHS.some((path) => pathname.startsWith(path))) {
      return NextResponse.next();
    }

    const sessionToken = request.cookies.get('bank-session')?.value;

    if (!sessionToken) {
      const loginUrl = new URL('/login', request.url);
      loginUrl.searchParams.set('from', pathname);
      return NextResponse.redirect(loginUrl);
    }

    // Проверяем токен на edge (например, verifyJWT без БД)
    const isValid = await verifySessionToken(sessionToken);

    if (!isValid) {
      // Пробуем silent refresh через refresh-токен
      const refreshToken = request.cookies.get('bank-refresh')?.value;
      if (!refreshToken) {
        return NextResponse.redirect(new URL('/login', request.url));
      }

      const newSession = await refreshSessionToken(refreshToken);
      if (!newSession) {
        return NextResponse.redirect(new URL('/login', request.url));
      }

      // Обновляем cookie без редиректа — пользователь ничего не замечает
      const response = NextResponse.next();
      response.cookies.set('bank-session', newSession.accessToken, {
        httpOnly: true,
        secure: true,
        sameSite: 'strict',
        maxAge: 15 * 60, // 15 минут
        path: '/',
      });
      return response;
    }

    return NextResponse.next();
  };
}
```

```typescript
// apps/portal-app/middleware.ts
import { createAuthMiddleware } from '@bank/auth/middleware';
export const middleware = createAuthMiddleware();
export const config = { matcher: ['/((?!_next/static|_next/image|favicon.ico).*)'] };
```

### JWT — реализация verifySessionToken (Edge-compatible)

Используем `jose` — единственную JWT-библиотеку, работающую в Edge Runtime (без Node.js `crypto`).

```typescript
// packages/auth/src/jwt.ts
import { SignJWT, jwtVerify, type JWTPayload } from 'jose';

const getSecret = () => new TextEncoder().encode(process.env.JWT_SECRET!);

export interface SessionPayload extends JWTPayload {
  user: { id: string; name: string; accounts: string[]; roles: string[] };
}

// Проверка access-токена — Edge-compatible, используется в middleware
export async function verifySessionToken(
  token: string
): Promise<SessionPayload | null> {
  try {
    const { payload } = await jwtVerify<SessionPayload>(token, getSecret(), {
      algorithms: ['HS256'],
      audience: 'bank-frontend', // защита от токенов других систем
    });
    return payload;
  } catch {
    return null; // истёк или невалиден
  }
}

// Silent refresh — вызов к отдельному auth-service
export async function refreshSessionToken(
  refreshToken: string
): Promise<{ accessToken: string } | null> {
  try {
    const res = await fetch(`${process.env.AUTH_SERVICE_URL}/api/refresh`, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ refreshToken }),
      signal: AbortSignal.timeout(3000), // не блокируем пользователя надолго
    });
    if (!res.ok) return null;
    return res.json() as Promise<{ accessToken: string }>;
  } catch {
    return null;
  }
}

// Создание токена (только в login Server Action, никогда на клиенте)
export async function signSessionToken(
  user: SessionPayload['user']
): Promise<string> {
  return new SignJWT({ user })
    .setProtectedHeader({ alg: 'HS256' })
    .setAudience('bank-frontend')
    .setIssuedAt()
    .setExpirationTime('15m')
    .sign(getSecret());
}
```

### Получение пользователя в Server Component

```typescript
// packages/auth/src/server.ts
import { cookies } from 'next/headers';
import { cache } from 'react';
import { verifySessionToken } from './jwt';

export interface BankUser {
  id: string;
  name: string;
  accounts: string[];
  roles: ('LOANS_READ' | 'LOANS_WRITE' | 'TRANSFERS' | 'ADMIN')[];
}

// cache() мемоизирует результат на время одного HTTP-запроса.
// Если 5 Server Components вызывают getCurrentUser() — JWT верифицируется
// ровно один раз, остальные получают уже готовый результат.
export const getCurrentUser = cache(async (): Promise<BankUser | null> => {
  const cookieStore = await cookies();
  const token = cookieStore.get('bank-session')?.value;
  if (!token) return null;
  const payload = await verifySessionToken(token);
  return (payload?.user as BankUser) ?? null;
});
```

```typescript
// apps/loans-app/app/page.tsx — Server Component
import { getCurrentUser } from '@bank/auth/server';
import { redirect } from 'next/navigation';

export default async function LoansPage() {
  const user = await getCurrentUser();

  // Проверка прав на чтение кредитов
  if (!user?.roles.includes('LOANS_READ')) {
    redirect('/access-denied');
  }

  // ✅ Безопасно — bankingApiKey никогда не попадёт в бандл клиента
  const loans = await fetch(`${process.env.LOANS_API_URL}/api/loans`, {
    headers: {
      Authorization: `Bearer ${process.env.BANKING_API_KEY}`,
      'X-User-Id': user.id,
    },
    next: { revalidate: 30 }, // ISR-кэш на 30 секунд
  });

  const data = await loans.json();
  return <LoansList loans={data} />;
}
```

### CSRF Protection в Server Actions

```typescript
// apps/loans-app/app/apply/actions.ts
'use server';

import { getCurrentUser } from '@bank/auth/server';
import { headers } from 'next/headers';

export async function submitLoanApplication(formData: FormData) {
  const user = await getCurrentUser();
  if (!user) throw new Error('Unauthorized');

  // ✅ Server Actions в Next.js автоматически включают CSRF-защиту
  // через Origin-проверку. Дополнительно можно проверить заголовок.
  const headersList = await headers();
  const origin = headersList.get('origin');
  if (origin !== process.env.NEXT_PUBLIC_APP_URL) {
    throw new Error('CSRF check failed');
  }

  // Отправляем в backend
  const amount = formData.get('amount');
  const term = formData.get('term');
  // ...
}
```

---
