## 6. Подход 4 — iFrames

Самый старый подход. До сих пор встречается в legacy корпоративных системах.

```html
<!-- portal-app: встраиваем legacy-систему в iframe -->
<iframe
  src="https://legacy-loans.bank-internal.com/apply"
  title="Loan Application"
  sandbox="allow-scripts allow-forms allow-same-origin"
  allow="payment"
  loading="lazy"
  style="width: 100%; height: 800px; border: none;"
/>
```

### Коммуникация между iframe и host

```typescript
// Host → iFrame
const iframe = document.querySelector<HTMLIFrameElement>('#loans-frame');
iframe?.contentWindow?.postMessage(
  { type: 'USER_AUTHENTICATED', payload: { userId: '123' } },
  'https://legacy-loans.bank-internal.com' // ⚠️ ВСЕГДА указывайте origin!
);

// iFrame слушает host
window.addEventListener('message', (event) => {
  // ⚠️ КРИТИЧНО: проверяем origin перед обработкой
  if (event.origin !== 'https://bank.com') return;
  const { type, payload } = event.data;
  if (type === 'USER_AUTHENTICATED') {
    // инициализируем сессию
  }
});
```

### ✅ Плюсы iFrames

- **Максимальная изоляция** — отдельный browsing context, отдельный JS runtime, отдельная память.
- **Идеально для legacy-интеграции** — вставить старую Java-систему в современный портал.
- **Простота** — никаких npm-пакетов и бандлеров.

### ❌ Минусы iFrames

- **UX катастрофа:** Нет нативной интеграции с browser history, плохой accessibility, двойной скроллбар.
- **SEO = 0:** Контент iframe не индексируется.
- **Security:** Clickjacking-атаки, CSP-политики усложняются.
- **Responsive** — управление высотой iframe динамически — отдельный квест.

**Вывод:** Используем **только для временной интеграции legacy** на период миграции. Не строим новое на iFrames.

---
