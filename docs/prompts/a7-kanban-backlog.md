# A7 (optional): Create `docs/status.md` as backlog and progress tracker

> Flow A · Run after: C2 · Model: `opus`/`opusplan` · Effort: `high`/`xhigh` · Fresh session
>
> This prompt reviews all documents to split the work completely, without missing infrastructure/UI areas, then writes the result into `docs/status.md` in the repo. `docs/status.md` is the only place that tracks progress; card status is shown by Markdown checkboxes. Do not use external tools (Kanban MCP, CSV import files, third-party services).

```text
Task: create the file `docs/status.md`, containing the initial backlog and used to track progress. Use only Claude Code's built-in tools (read/write files); do NOT call MCP or any external Kanban tool, do NOT export CSV.

Read (glossary and review-checklist are already loaded via CLAUDE.md): `docs/prd.md`; the Modules and Data model sections of `docs/architecture.md`; sections 2-3 of `docs/ux.md`; sections 1-6 of `docs/deploy.md`; section 5 of `docs/conventions.md`. For `docs/decision-logs/` read only the front matter (`head -12`), not the content.

Requirements:
- Cover every area, not just the backend: include cards for setting up infrastructure/CI-CD per deploy.md, placed before any card that needs a real deployment; each user-facing feature has its own UI card per ux.md.
- Each card is small enough to finish in 1 session with the agent and meet the DoD. Split a card that is too large.
- Each card: card code (KAI-1, KAI-2...), title (using the exact glossary terms), a 1-3 sentence description, acceptance criteria as observable behavior, FR/NFR codes, dependent cards, epic.
- Order by dependency (foundations first, e.g. Identity before Billing), not by FR code order. Split into phases, each phase grouping cards that can be done in parallel.
- Every FR/NFR must have at least 1 card.

Structure of `docs/status.md` (links to other documents use relative paths within `docs/`, e.g. `[prd.md](prd.md)`):
1. A list of phases, each with a checklist `- [ ] KAI-1 Title` plus epic and dependent cards. Card status is shown by checkbox (`[ ]` not done, `[~]` Review, `[x]` Done).
2. Details of each card (description, acceptance criteria, FR/NFR) placed under the checklist or in a separate section at the end of the file.
3. An FR/NFR → card cross-reference table, and the FR/NFRs that have no card, with the reason.
4. Update convention: when a card's status changes, edit the checkbox in the Phase section and the acceptance-criteria checkboxes in the same commit.

After writing the file, summarize in chat: number of phases, number of cards, FR/NFRs without cards (if any). Do not commit; wait for my confirmation.
```
