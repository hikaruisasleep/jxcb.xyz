# How to Walk the System Map

The `jxcb` repository itself is the source of truth. This map cites `path:line` and never replaces source files.

## Universes

| Universe | Meaning |
|---|---|
| `live` | In force. Implement and cite against these. |
| `leftover` | Still present, no longer the main path. Touch only if that path is in scope. |
| `ghost` | Named or filed, not wired. Do not implement against these. |

## Reading Protocol

1. Start at [AGENTS.md](AGENTS.md) to pick the relevant cluster.
2. Open the cluster's `_index.md` to find the specific card.
3. Open only the card(s) you need; follow `See` links directly to source.
4. Never slurp all of `objects/` at once.
