## 5. Подход 3 — Web Components

**Custom Elements** — нативный браузерный стандарт. Работает в любом фреймворке или без него.

```typescript
// packages/ui/src/bank-button.ts
class BankButton extends HTMLElement {
  static observedAttributes = ['variant', 'disabled'];

  connectedCallback() {
    this.render();
  }

  attributeChangedCallback() {
    this.render();
  }

  render() {
    const variant = this.getAttribute('variant') ?? 'primary';
    const disabled = this.hasAttribute('disabled');

    this.innerHTML = `
      <button 
        class="bank-btn bank-btn--${variant}"
        ${disabled ? 'disabled' : ''}
        part="button"
      >
        <slot></slot>
      </button>
    `;
  }
}

customElements.define('bank-button', BankButton);
```

```html
<!-- Работает в любом контексте: React, Vue, Angular, vanilla -->
<bank-button variant="primary">Подать заявку</bank-button>
```

### React-обёртка для Web Components

```typescript
// packages/ui/src/react/BankButton.tsx
'use client';
import React, { useRef, useEffect } from 'react';
import '../bank-button'; // регистрируем Custom Element

interface Props {
  variant?: 'primary' | 'secondary' | 'danger';
  disabled?: boolean;
  onClick?: () => void;
  children: React.ReactNode;
}

export function BankButton({ variant = 'primary', disabled, onClick, children }: Props) {
  const ref = useRef<HTMLElement>(null);

  useEffect(() => {
    const el = ref.current;
    if (!el || !onClick) return;
    el.addEventListener('click', onClick);
    return () => el.removeEventListener('click', onClick);
  }, [onClick]);

  return (
    <bank-button ref={ref} variant={variant} disabled={disabled || undefined}>
      {children}
    </bank-button>
  );
}
```

### ✅ Плюсы Web Components

- **Framework-agnostic** — если банк хочет мигрировать с React на что-то другое.
- **Нативная изоляция стилей** через Shadow DOM.
- **Нет runtime-зависимостей.**

### ❌ Минусы Web Components

- **SSR — боль.** Shadow DOM не рендерится на сервере нативно (нужен Declarative Shadow DOM, поддержка ещё не везде).
- **TypeScript** — типы кастомных элементов требуют ручного объявления.
- **React 19** плохо дружит с двусторонним биндингом в Custom Elements (известная проблема).
- Не заменяет архитектуру MFE, только решает задачу shared UI.

**Вывод для банка:** Web Components отлично подходят для **Design System компонентов** (кнопки, инпуты, иконки), но не для организации макроархитектуры.

---
