---
type: object
status: verified
universe: live
date: 2026-12-08
commit: ce480d0
---

# Build & Lint Config (`package.json`, `vite.config.ts`, `mdsvex.config.js`)

Vite + SvelteKit + `mdsvex` + Tailwind + TypeScript + ESLint/Prettier configuration.

## Why this shape

`vite.config.ts` wires `@sveltejs/adapter-node` (`out: 'build'`), `svelte-preprocess` (PostCSS + SCSS), and `mdsvex` (`remark-math` + `rehype-katex-svelte`).

## Shape

- `package.json:5-14`: scripts `dev`, `build`, `preview`, `test`, `check`, `lint`, `format`.
- `package.json:46-49`: `#lib` / `#lib/*` subpath imports.
- `vite.config.ts:14-33`: `sveltekit` plugin with `.svelte`, `.svx`, `.md`, `.svelte.md` extensions and `adapter-node`.
- `mdsvex.config.js:5-13`: `remark-math` and `rehype-katex-svelte`.

## Connected to

- **joins**: [../content/posts.md](../content/posts.md), [../ui/styles.md](../ui/styles.md), [tests.md](tests.md)

## If you change this

- **Hits**: build output (`build/`), markdown compilation, SCSS variable injection, and `#lib` import resolution.
- **Does not hit**: `static/` file contents.

## Surfaces

- `npm run build`, `npm run check`, `npm run lint`.

## See

- [package.json](../../../package.json)
- [vite.config.ts](../../../vite.config.ts)
- [mdsvex.config.js](../../../mdsvex.config.js)
