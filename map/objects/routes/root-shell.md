---
type: object
status: verified
universe: live
date: 2026-12-08
commit: ce480d0
---

# Root Shell (`src/routes/+layout*`, `+page.svelte`)

Top-level SvelteKit shell that wraps every route, sets trailing-slash behavior, loads global styles, and derives the page `<title>`.

## Why this shape

Global SCSS and Tailwind are imported once at the root layout so child routes and `mdsvex` posts inherit them without per-page imports.

## Shape

- `src/routes/+layout.server.ts:1`: exports `trailingSlash = 'always'`.
- `src/routes/+layout.svelte:2-4`: imports `#lib/styles/scss.scss`, `#lib/styles/tailwind.postcss`, and `$app/state` (`page`).
- `src/routes/+layout.svelte:20-24`: derives `<title>` as `jxcb | <dot-joined-path>` or `jxcb`.
- `src/routes/+page.svelte`: landing page.

## Connected to

- **owns**: [app-routes.md](app-routes.md), [section-routes.md](section-routes.md)
- **joins**: [../ui/styles.md](../ui/styles.md)

## If you change this

- **Hits**: every route's `<title>`, global CSS cascade, and trailing-slash URL resolution.
- **Does not hit**: `mdsvex` markdown parsing rules ([../tooling/build-config.md](../tooling/build-config.md)).

## Surfaces

- SvelteKit router (SSR + CSR).

## See

- [src/routes/+layout.svelte](../../../src/routes/+layout.svelte)
- [src/routes/+layout.server.ts](../../../src/routes/+layout.server.ts)
