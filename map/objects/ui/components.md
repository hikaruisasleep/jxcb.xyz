---
type: object
status: verified
universe: live
date: 2026-12-08
commit: ce480d0
---

# Components & Actions (`src/lib/components/`, `src/lib/actions/`)

Reusable Svelte 5 UI components and DOM actions imported via `#lib/*`.

## Why this shape

`package.json:46-49` maps `#lib/*` to `./src/lib/*`, keeping imports decoupled from relative route depth.

## Shape

- `src/lib/components/Header.svelte`: site header.
- `src/lib/components/home/`: per-section home page components (`IcarusSection.svelte`, `KreideprinzSection.svelte`, `CrystallizeSection.svelte`, `HikaruSection.svelte`).
- `src/lib/components/kreideprinz/`: Kreideprinz-specific components.
- `src/lib/actions/useViewportAction.js`: viewport intersection action.

## Connected to

- **joins**: [../routes/section-routes.md](../routes/section-routes.md), [styles.md](styles.md)

## If you change this

- **Hits**: any route or post importing `#lib/components/*` or `#lib/actions/*`.
- **Does not hit**: `mdsvex` config or `static/` files.

## Surfaces

- Svelte 5 components and routes.

## See

- [src/lib/components/Header.svelte](../../../src/lib/components/Header.svelte)
- [src/lib/actions/useViewportAction.js](../../../src/lib/actions/useViewportAction.js)
