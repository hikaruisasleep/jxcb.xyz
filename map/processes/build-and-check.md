---
type: process
status: verified
universe: live
date: 2026-12-08
commit: ce480d0
consumes:
  - ../objects/tooling/build-config.md
  - ../objects/tooling/tests.md
produces:
  - build/
---

# Build & Check

**Input** → `src/`, `static/`, `package.json`
**Movement** → Type-check, lint, Vite/adapter-node build, Playwright E2E
**Output** → `build/` Node server bundle

## Steps

1. `npm run check` — `svelte-kit sync && svelte-check --tsconfig ./tsconfig.json` (`package.json:10`).
2. `npm run lint` — `prettier --check . && eslint .` (`package.json:12`).
3. `npm run build` — `vite build` with `@sveltejs/adapter-node` outputting to `build/` (`vite.config.ts:32`).
4. `npm run test` — `playwright test` (`package.json:9`).

## If you change this

- **Hits**: CI/CD, local verification, and `build/` output.
- **Does not hit**: runtime route logic directly.
