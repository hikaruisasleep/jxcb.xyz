# jxcb System Map

Walkable graph of the `jxcb` SvelteKit repository: nouns (`objects/`), verbs (`processes/`), and change-impact index (`effects/`).

## Routing

| Task | Go to |
|---|---|
| Understand how to walk this map & universes | [CONTEXT.md](CONTEXT.md) |
| Browse all noun clusters | [objects/CONTEXT.md](objects/CONTEXT.md) |
| Check routes & layouts (`src/routes/`) | [objects/routes/_index.md](objects/routes/_index.md) |
| Check posts & static assets (`src/lib/posts/`, `static/`) | [objects/content/_index.md](objects/content/_index.md) |
| Check components, actions, styles (`src/lib/`) | [objects/ui/_index.md](objects/ui/_index.md) |
| Check build, lint, test, mdsvex config | [objects/tooling/_index.md](objects/tooling/_index.md) |
| Check repeating workflows (render, build) | [processes/content-render.md](processes/content-render.md), [processes/build-and-check.md](processes/build-and-check.md) |
| Check change-impact ("what else moves?") | [effects/CONTEXT.md](effects/CONTEXT.md) |
| Check planned / unimplemented work | [backlog.md](backlog.md) |
| Node types & frontmatter schema | [_meta/schema.md](_meta/schema.md) |

## Name Collisions

- `kreideprinz`: exists both as a route (`src/routes/(sections)/kreideprinz`) and as a post/component namespace (`src/lib/posts/kreideprinz`, `src/lib/components/kreideprinz`).
