---
type: object
status: verified
universe: live
date: 2026-12-08
commit: ce480d0
---

# Playwright Tests (`playwright.config.ts`, `tests/`)

End-to-end Playwright test suite.

## Why this shape

Runs against the built/previewed SvelteKit app via `npm run test` (`package.json:9`).

## Shape

- `playwright.config.ts`: Playwright configuration.
- `tests/test.ts`: E2E test cases.

## Connected to

- **joins**: [build-config.md](build-config.md), [../routes/root-shell.md](../routes/root-shell.md)

## If you change this

- **Hits**: `npm run test` verification.
- **Does not hit**: `vite build` output or `mdsvex` compilation.

## Surfaces

- `npm run test` (`playwright test`).

## See

- [playwright.config.ts](../../../playwright.config.ts)
- [tests/test.ts](../../../tests/test.ts)
