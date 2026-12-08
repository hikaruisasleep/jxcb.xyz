---
type: object
status: verified
universe: live
date: 2026-12-08
commit: ce480d0
---

# App Routes (`src/routes/(app)/`)

Route group for standard application pages (currently `/about/`).

## Why this shape

`(app)` isolates standard app layout chrome from `(sections)` showcase/article routes without adding a URL segment.

## Shape

- `src/routes/(app)/+layout.svelte`: group layout.
- `src/routes/(app)/about/`: `/about/` page.

## Connected to

- **owned-by**: [root-shell.md](root-shell.md)
- **looks-like-but-is-not**: [section-routes.md](section-routes.md)

## If you change this

- **Hits**: `/about/` layout and navigation.
- **Does not hit**: `(sections)` routes (`/crystallize/`, `/hikaru/`, `/icarus/`, `/kreideprinz/`).

## Surfaces

- SvelteKit router.

## See

- `src/routes/(app)/+layout.svelte` (`../../../src/routes/(app)/+layout.svelte`)
