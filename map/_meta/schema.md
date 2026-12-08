# System Map Schema

Closed set of node types for `map/`:

- `object`: a durable noun (route group, content collection, UI module, config/tooling unit). Template: `../_templates/object.md`.
- `process`: a repeating movement (render pipeline, build/test flow). Template: `../_templates/process.md`.

## Status Lifecycle

- `stub`: frontmatter only, not yet verified against source.
- `verified`: checked against source with `date`, `commit`/`branch`, and `path:line` citations.
- `stale`: source changed since last verification.
