---
type: process
status: verified
universe: live
date: 2026-12-08
commit: ce480d0
consumes:
  - ../objects/content/posts.md
  - ../objects/tooling/build-config.md
produces:
  - ../objects/routes/section-routes.md
---

# Content Render (`mdsvex` + KaTeX)

**Input** → `src/lib/posts/*.md` | `.svx` | `.svelte.md`
**Movement** → `mdsvex` compiles markdown + `remark-math` + `rehype-katex-svelte` into Svelte components
**Output** → Rendered Svelte components imported by `(sections)` routes

## Steps

1. Vite matches `.svelte`, `.svx`, `.md`, `.svelte.md` (`vite.config.ts:15`).
2. `svelte-preprocess` handles PostCSS and auto-prepends `variables.scss` (`vite.config.ts:19-25`).
3. `mdsvex(mdsvexConfig)` parses markdown, runs `remark-math` and `rehype-katex-svelte` (`mdsvex.config.js:10-12`).

## If you change this

- **Hits**: all markdown posts in `src/lib/posts/`.
- **Does not hit**: `static/` assets or `(app)/about/`.
