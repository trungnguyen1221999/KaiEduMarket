# B7: Close the reconstruction

> Flow B · Run after: C2 · Model: `opus` · Effort: `high` · Fresh session

```text
Task: close out the documentation reconstruction. Do not change code. Do not read all of docs/; use only grep and read exactly the sections named below.

1. `grep -rn "NEEDS CONFIRMATION\|NEEDS CLARIFICATION\|PROPOSED - NEEDS REVIEW" docs/ CLAUDE.md --exclude-dir=_discovery`, then print 1 table: file, section, what needs confirmation, whom to ask. Do not resolve anything yourself.

2. Collect the work that needs Kanban cards from exactly these sources (use grep to find the heading lines, then Read only that passage): section 7 "Risks & technical debt" of `docs/architecture.md`, section 9 "UX gaps" of `docs/ux.md`, section 10 "Operational gaps" of `docs/deploy.md`, the section "Work needing cards" of `docs/conventions.md` (if any), `docs/_discovery/11-risks.md`, `docs/_discovery/13-terminology-debt.md`. Merge duplicates. One table row per item: proposed card title, 1-2 sentence description, location, proposed priority (High for security or data-loss risks; terminology debt exposed in the public API or DB schema must state that it needs a migration plan and backward compatibility). Output to chat; if I ask, also output a temporary file `backlog-import.csv` (do NOT commit). If there is an MCP connection to a Kanban tool, create cards only when I confirm.

3. `grep -rn "_discovery" docs/ CLAUDE.md --exclude-dir=_discovery`: permanent files must not reference temporary files. If any do, tell me.

4. If `docs/_discovery/legacy-docs/` exists, ask me whether to keep it; if it should be kept, move it to `docs/legacy/` before deleting.

5. Only after I confirm that steps 1 and 2 have been handled: delete the `docs/_discovery/` directory. Do not delete before confirmation.
```
