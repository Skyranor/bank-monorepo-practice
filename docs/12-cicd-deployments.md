## 12. CI/CD и независимые деплои

### Turbo Prune — изолированная сборка зоны

```bash
# Создаём изолированный артефакт только для loans-app
# со всеми его dependencies (транзитивными)
pnpm turbo prune @bank/loans-app --docker
```

### Dockerfile для зоны

```dockerfile
# === Stage 1: Dependencies ===
FROM node:22-alpine AS deps
RUN corepack enable pnpm

WORKDIR /app
# Turbo prune создал минимальный package.json и lockfile
COPY out/json/ .
RUN pnpm install --frozen-lockfile

# === Stage 2: Builder ===
FROM node:22-alpine AS builder
RUN corepack enable pnpm

WORKDIR /app
COPY --from=deps /app/node_modules ./node_modules
COPY out/full/ .

# Собираем только loans-app (Turborepo использует кэш)
RUN pnpm turbo build --filter=@bank/loans-app

# === Stage 3: Runner ===
FROM node:22-alpine AS runner

WORKDIR /app
ENV NODE_ENV=production

# Минимальный runtime — только то, что нужно Next.js
COPY --from=builder /app/apps/loans-app/.next/standalone ./
COPY --from=builder /app/apps/loans-app/.next/static ./apps/loans-app/.next/static
COPY --from=builder /app/apps/loans-app/public ./apps/loans-app/public

EXPOSE 3001
CMD ["node", "apps/loans-app/server.js"]
```

```typescript
// apps/loans-app/next.config.ts — добавляем standalone output
const nextConfig: NextConfig = {
  basePath: '/loans',
  assetPrefix: '/loans-static',
  output: 'standalone', // ← для Docker
  transpilePackages: ['@bank/ui', '@bank/auth'],
};
```

### GitHub Actions — независимый деплой зоны

```yaml
# .github/workflows/deploy-loans.yml
name: Deploy Loans Zone

on:
  push:
    branches: [main]
    paths:
      - 'apps/loans-app/**'
      - 'packages/ui/**'
      - 'packages/auth/**'

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: pnpm/action-setup@v4
        with:
          version: 9

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '22'
          cache: 'pnpm'

      - name: Install dependencies
        run: pnpm install --frozen-lockfile

      - name: Build (with Turborepo cache)
        run: pnpm turbo build --filter=@bank/loans-app
        env:
          TURBO_TOKEN: ${{ secrets.TURBO_TOKEN }}
          TURBO_TEAM: ${{ secrets.TURBO_TEAM }}

      - name: Build Docker image
        run: |
          pnpm turbo prune @bank/loans-app --docker
          docker build -f apps/loans-app/Dockerfile -t bank/loans-app:${{ github.sha }} .

      - name: Deploy to Kubernetes
        run: |
          kubectl set image deployment/loans-app \
            loans-app=bank/loans-app:${{ github.sha }} \
            --namespace=bank-production
```

---
