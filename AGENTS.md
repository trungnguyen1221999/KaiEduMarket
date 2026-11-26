# AGENTS.md

The rules for every agent working in this repository are in [CLAUDE.md](CLAUDE.md). It is the single source; this file only makes them reachable by agents that do not read `CLAUDE.md` automatically.

Before any task:

1. Read `CLAUDE.md` completely and follow it.
2. `CLAUDE.md` says `docs/domain-glossary.md` and `docs/review-checklist.md` are preloaded through `@import`. Not every agent supports `@import`, so read both files yourself at the start of every task.
3. Load the other documents in `docs/` by section as `CLAUDE.md` section 1 describes.

Do not copy rules from `CLAUDE.md` into this file, so the two cannot drift apart.
