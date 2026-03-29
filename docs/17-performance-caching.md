## 17. Кэширование статики и плавные переходы

### В чём реальная проблема

Переход через `<a href="/loans">` — это **полная навигация браузера**:

```
Клик на /loans
    │
    ▼
1. Браузер отправляет GET /loans          (сеть: ~50ms)
2. portal-app rewrite → loans-app        (rewrite: ~5ms)
3. loans-app рендерит HTML на сервере    (SSR: ~100ms)
4. Браузер получает HTML                 (сеть: ~50ms)
5. Браузер запрашивает JS/CSS бандлы    (сеть: ???)  ← вот проблема
6. React инициализируется (hydration)   (~50-200ms)
7. Страница интерактивна                ✅

Шаг 5 — если бандлы не в кэше: +200-500ms и белый экран
Шаг 5 — если бандлы в кэше браузера: ~0ms
```

### Стратегия 1 — Иммутабельные URL + правильный Cache-Control

Next.js автоматически хэширует имена файлов:

```
/loans-static/_next/static/chunks/app/page-3f8a2b1c.js  ← хэш в имени
```

Это значит: файл с таким именем **никогда не изменится**. Можно кэшировать бесконечно.

```typescript
// apps/loans-app/next.config.ts
const nextConfig: NextConfig = {
  basePath: '/loans',
  assetPrefix: '/loans-static',

  // Добавляем правильные Cache-Control заголовки
  async headers() {
    return [
      {
        // Статические ассеты с хэшем — кэшируем на год (immutable)
        source: '/loans-static/_next/static/:path*',
        headers: [
          {
            key: 'Cache-Control',
            value: 'public, max-age=31536000, immutable',
          },
        ],
      },
      {
        // HTML-страницы — не кэшируем (персональные данные!)
        source: '/loans/:path*',
        headers: [
          {
            key: 'Cache-Control',
            value: 'private, no-cache, no-store, must-revalidate',
          },
        ],
      },
    ];
  },
};
```

### Стратегия 2 — CDN перед каждой зоной

```
Browser
  │
  ▼
CDN (CloudFront / Fastly / Akamai)
  │
  ├─ /loans-static/* → MISS первый раз, HIT все последующие
  │   Cache-Control: immutable → CDN держит год
  │
  └─ /loans/* → всегда MISS (private, персональные данные)
               → прокидываем в loans-app
```

```yaml
# Пример: CloudFront Behavior для статики loans
- PathPattern: /loans-static/*
  CachePolicyId: Managed-CachingOptimized  # 365 дней
  OriginRequestPolicyId: Managed-CORS-S3Origin
  Compress: true

- PathPattern: /loans/*
  CachePolicyId: Managed-CachingDisabled   # no-cache
  OriginRequestPolicyId: Managed-AllViewer # пробрасываем cookies
```

### Стратегия 3 — Prefetch статики при hover

Пользователь навёл курсор на "Кредиты" → у нас ~200ms до клика → используем их для preload JS следующей зоны.

```typescript
// packages/ui/src/components/AppShell/BankNav.tsx
'use client';

// Маппинг зоны → URL первого чанка (статический список)
// Обновляется при деплое каждой зоны через environment variable
const ZONE_PREFETCH_URLS: Record<string, string[]> = {
  loans: [
    `${process.env.NEXT_PUBLIC_LOANS_STATIC}/loans-static/_next/static/chunks/main.js`,
    `${process.env.NEXT_PUBLIC_LOANS_STATIC}/loans-static/_next/static/css/app.css`,
  ],
  transfers: [
    `${process.env.NEXT_PUBLIC_TRANSFERS_STATIC}/transfers-static/_next/static/chunks/main.js`,
  ],
};

function prefetchZoneAssets(zone: string) {
  const urls = ZONE_PREFETCH_URLS[zone];
  if (!urls) return;

  urls.forEach((url) => {
    // Используем <link rel="prefetch"> — низкий приоритет, не блокирует
    const link = document.createElement('link');
    link.rel = 'prefetch';
    link.href = url;
    link.as = url.endsWith('.css') ? 'style' : 'script';
    document.head.appendChild(link);
  });
}

export function BankNav({ activeZone }: { activeZone?: string }) {
  return (
    <nav aria-label="Основная навигация">
      <ul role="list">
        {NAV_ITEMS.map((item) => (
          <li key={item.href}>
            <a
              href={item.href}
              aria-current={activeZone === item.zone ? 'page' : undefined}
              // Prefetch при hover — даём браузеру 200ms форы
              onMouseEnter={() => prefetchZoneAssets(item.zone)}
              // На touch-устройствах — при focus
              onFocus={() => prefetchZoneAssets(item.zone)}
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

### Стратегия 4 — Skeleton при инициализации зоны

Пока новая зона грузит JS и гидрирует React — показываем skeleton, который пришёл в HTML от SSR. Моргания нет.

```typescript
// apps/loans-app/app/loading.tsx  ← Next.js Streaming UI
// Этот компонент стримится сразу, до данных
export default function LoansLoading() {
  return (
    <div className="loans-skeleton" aria-busy="true" aria-label="Загрузка кредитов">
      <div className="skeleton-header" />
      {Array.from({ length: 3 }).map((_, i) => (
        <div key={i} className="skeleton-card">
          <div className="skeleton-line skeleton-line--wide" />
          <div className="skeleton-line skeleton-line--medium" />
          <div className="skeleton-line skeleton-line--narrow" />
        </div>
      ))}
    </div>
  );
}
```

```css
/* packages/ui/src/styles/skeleton.css */
.skeleton-header,
.skeleton-line,
.skeleton-card {
  background: linear-gradient(
    90deg,
    var(--bank-color-skeleton-base) 25%,
    var(--bank-color-skeleton-shine) 50%,
    var(--bank-color-skeleton-base) 75%
  );
  background-size: 200% 100%;
  animation: skeleton-shimmer 1.5s infinite;
  border-radius: var(--bank-radius-sm);
}

@keyframes skeleton-shimmer {
  0%   { background-position: 200% 0; }
  100% { background-position: -200% 0; }
}
```

### Почему Service Worker здесь — оверкилл (и почему его часто нет в банках)

```
❌ Причина 1 — CSP блокирует регистрацию SW
Content-Security-Policy: script-src 'self' ... 
— SW должен быть на том же origin, но в Multi-Zones статика
  на /loans-static/, а SW регистрируется на /. Конфликт политик.

❌ Причина 2 — Обновление SW = головная боль с версиями
Если loans-app задеплоил новую версию, но старый SW закэшировал
старый бандл — пользователь видит старый UI до следующего визита.
В банке это может быть security-проблемой.

❌ Причина 3 — Сложность отладки
"У меня SW закэшировал ответ API" — классическая ловушка, которая
стоила нескольким командам нескольких дней.

✅ Достаточно: immutable URL + CDN + prefetch on hover + skeleton
   Это даёт 90% UX выгоды при 10% сложности SW.
```

### Итоговая цепочка для плавных переходов

```
Пользователь наводит на "Кредиты"
    │
    ▼
onMouseEnter → prefetchZoneAssets('loans')
    │  браузер тихо загружает JS/CSS в фоне (rel=prefetch)
    │
Пользователь кликает
    │
    ▼
GET /loans → loans-app SSR
    │  HTML приходит быстро (SSR)
    │  skeleton показывается мгновенно (loading.tsx)
    │
    ▼
Браузер запрашивает JS/CSS
    │  ✅ Уже в кэше браузера (CDN отдал с max-age=31536000)
    │  ✅ Или уже prefetch-нуто за 200ms до клика
    │
    ▼
Hydration → страница интерактивна
    │  Skeleton заменяется реальным контентом
    ▼
✅ Переход: 150-300ms вместо 600-1000ms
```

---

*Документ обновлён: март 2026 | Next.js 15.3 | React 19 | Turborepo 2.5 | pnpm 9 | Hono 4.x | OpenTelemetry 1.x*
