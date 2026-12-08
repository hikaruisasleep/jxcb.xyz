---
type: object
status: verified
universe: live
date: 2026-12-08
commit: ce480d0
---

# Stylesheets (`src/lib/styles/`)

Global SCSS, Tailwind PostCSS, shared SCSS variables, and Prism Gruvbox syntax theme.

## Why this shape

`vite.config.ts:22,38` auto-prepends `src/lib/styles/variables.scss` to every SCSS block, while `src/routes/+layout.svelte:2-3` loads `scss.scss` and `tailwind.postcss` globally.

## Shape

- `src/lib/styles/variables.scss`: auto-prepended SCSS variables (`vite.config.ts:22,38`).
- `src/lib/styles/scss.scss`: global SCSS entry.
- `src/lib/styles/tailwind.postcss`: Tailwind entry.
- `src/lib/styles/prism-gruvbox-dark.css`: code block theme.

## Connected to

- **joins**: [../routes/root-shell.md](../routes/root-shell.md), [../tooling/build-config.md](../tooling/build-config.md)

## If you change this

- **Hits**: `variables.scss` affects every SCSS block in the app; `scss.scss` / `tailwind.postcss` affect global styling.
- **Does not hit**: `static/` assets or Playwright test runner config.

## Surfaces

- Vite CSS preprocessor + `svelte-preprocess`.

## See

- [src/lib/styles/variables.scss](../../../src/lib/styles/variables.scss)
- [src/lib/styles/scss.scss](../../../src/lib/styles/scss.scss)
