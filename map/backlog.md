---
status: pending
universe: ghost
date: 2026-12-08
---

# Backlog

Planned changes not yet implemented (do not treat as live).

## Subdomain Routing (`<section>.domain.tld`)

- **Status**: Blocked on domain name purchase.
- **Goal**: Serve each `(sections)` route at `<section>.domain.tld` (`icarus`, `kreideprinz`, `crystallize`, `hikaru`) instead of `domain.tld/<section>`.
- **Plan**:
  1. Add universal `reroute` hook in `src/hooks.ts` mapping subdomain + path to `/<section>/...`.
  2. Configure wildcard DNS (`*.domain.tld`) and reverse proxy headers (`PROTOCOL_HEADER=x-forwarded-proto`, `HOST_HEADER=x-forwarded-host` for `@sveltejs/adapter-node`; do not hardcode a single `ORIGIN`).
  3. Update cross-subdomain links in [src/routes/+page.svelte](../src/routes/+page.svelte) (and nav/footer links) to support subdomain URLs in prod and path fallback in local dev.
  4. Update `<title>` derivation in [src/routes/+layout.svelte](../src/routes/+layout.svelte) so subdomain roots don't collapse to `jxcb`.
- **Related cards**: [objects/routes/root-shell.md](objects/routes/root-shell.md), [objects/routes/section-routes.md](objects/routes/section-routes.md).
