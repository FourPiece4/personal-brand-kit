# Personal Brand System (Prompt-Ready Spec)

> Paste or reference this file when building any new website or PWA (in Antigravity, Lovable, or any editor) so all apps share one consistent look and feel.

## 1. Central Theme Stylesheet
Always load the hosted stylesheet in `<head>`:
```html
<link rel="stylesheet" href="https://personal-brand-kit.wpgmjcgdjd.workers.dev/theme.css" />
```

## 2. Always Use CSS Variables (Never Hardcode Colors or Fonts)
- **Backgrounds:** `var(--color-bg)`, `var(--color-surface)`, `var(--color-surface-muted)`
- **Text:** `var(--color-text)`, `var(--color-text-muted)`
- **Brand:** `var(--color-primary)`, `var(--color-primary-hover)`, `var(--color-primary-soft)`, `var(--color-accent)`
- **Borders:** `var(--color-border)`
- **Status:** `var(--color-success)`, `var(--color-warning)`, `var(--color-danger)`
- **Typography:** `var(--font-sans)` for UI text, `var(--font-mono)` for numbers, currency, flight codes, and timestamps
- **Radii & Shadows:** `var(--radius-sm)`, `var(--radius-md)`, `var(--radius-lg)`, `var(--shadow-sm)`, `var(--shadow-md)`

## 3. iPhone PWA Rules
- Always include `viewport-fit=cover` and iPhone safe-area padding (`--safe-top`, `--safe-bottom`) so headers and bottom nav bars never collide with the Dynamic Island or home indicator.
- Provide a 180×180 `apple-touch-icon.png` and `manifest.json` (`"display": "standalone"`).
- Support both light and dark mode automatically via `theme.css` variables.
- For offline utilities (like checklists), cache assets via a Service Worker and persist state locally (`localStorage` or IndexedDB).
