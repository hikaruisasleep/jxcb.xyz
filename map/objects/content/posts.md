---
type: object
status: verified
universe: live
date: 2026-12-08
commit: ce480d0
---

# Markdown Posts (`src/lib/posts/`)

`mdsvex` markdown/Svelte-markdown posts organized by topic (`kreideprinz/`, `obsidian-vaults/`).

## Why this shape

Posts live in `src/lib/posts/` so they can be imported as Svelte components via `#lib/posts/...` and compiled by `mdsvex` with math support.

## Shape

- `src/lib/posts/kreideprinz/`: Kreideprinz-related posts.
- `src/lib/posts/obsidian-vaults/`: Obsidian vaults posts.
- Compiled via `mdsvex.config.js:6` (extensions `.svx`, `.md`, `.svelte.md`).

## Connected to

- **joins**: [../routes/section-routes.md](../routes/section-routes.md), [../tooling/build-config.md](../tooling/build-config.md)

## If you change this

- **Hits**: rendered post content and any route importing `#lib/posts/*`.
- **Does not hit**: `static/` assets or `(app)/about/`.

## Surfaces

- `mdsvex` preprocessor (`vite.config.ts:26`).

## See

- [mdsvex.config.js](../../../mdsvex.config.js)
