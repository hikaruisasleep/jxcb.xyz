---
type: object
status: verified
universe: live
date: 2026-12-08
commit: ce480d0
---

# Section Routes (`src/routes/(sections)/`)

Route group for the four main site sections: `crystallize`, `hikaru`, `icarus`, and `kreideprinz`.

## Why this shape

`(sections)` groups the four content/showcase sections under a shared section layout without adding `(sections)` to the URL path. `hikaru` unifies music and streaming/puzzle-gaming under one creator umbrella; `icarus` curates shipped tools (`pro-bilingual-gen`, `QuestBridge`, `Gurindam`) rather than a chronological dump of experiments; and `kreideprinz` repositions around lifelong learning and illustration while keeping the existing post and component namespaces intact.

## Shape

- `src/routes/(sections)/+layout.svelte`: shared section layout.
- `src/routes/(sections)/crystallize/`: `/crystallize/` (stylized as `crystxllize`) — showcases micro-visual lyric edits and high-impact rhythmic typography.
- `src/routes/(sections)/hikaru/`: `/hikaru/` — outward-facing creator persona covering music production, vocal synth work, and streaming/YouTube (variety games and puzzles).
- `src/routes/(sections)/icarus/`: `/icarus/` — curated engineering and creative-tech portfolio rather than a raw project archive.
- `src/routes/(sections)/kreideprinz/`: `/kreideprinz/` — lifelong learning log documenting the ongoing digital art and illustration journey post-graduation (also has matching post/component namespaces).

## Connected to

- **owned-by**: [root-shell.md](root-shell.md)
- **joins**: [../content/posts.md](../content/posts.md), [../ui/components.md](../ui/components.md)
- **looks-like-but-is-not**: [app-routes.md](app-routes.md)

## If you change this

- **Hits**: all four section pages and their shared layout.
- **Does not hit**: `(app)` routes (`/about/`).

## Surfaces

- SvelteKit router.

## See

- `src/routes/(sections)/+layout.svelte` (`../../../src/routes/(sections)/+layout.svelte`)
