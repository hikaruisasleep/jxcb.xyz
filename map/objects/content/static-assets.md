---
type: object
status: verified
universe: live
date: 2026-12-08
commit: ce480d0
---

# Static Assets (`static/`)

Unprocessed files served directly at the site root (`favicon.png`, `robots.txt`, `sitemap.xml`).

## Why this shape

Standard SvelteKit `static/` directory copied verbatim into the build output.

## Shape

- `static/favicon.png`
- `static/robots.txt`
- `static/sitemap.xml`

## Connected to

- **joins**: [../routes/root-shell.md](../routes/root-shell.md)

## If you change this

- **Hits**: root-served metadata/icons (`sitemap.xml`, `robots.txt`, `favicon.png`).
- **Does not hit**: Vite-bundled assets or `src/lib/` imports.

## Surfaces

- `@sveltejs/adapter-node` static output.

## See

- [static/sitemap.xml](../../../static/sitemap.xml)
