# Appendix: Migrating a project from kit v1.0 to v2.0

> Applies to a project initialized with kit v1.0 (it has `docs/decisions.md` and `docs/status.md`).
> Order: [C1](c1-decision-logs.md) → the prompt below → re-run [C2](c2-claude-md.md). C2 will merge with the old CLAUDE.md automatically.

```text
This repo uses the older version of the documentation kit: it has `docs/decisions.md` (a single-file decision journal) and `docs/status.md` (phases + checklist + Deferred Work + Blockers). Task: migrate to the new structure. Work on documents only; do not change code.

1. If `docs/decision-logs/README.md` and `docs/decision-logs/_template.md` do not exist, stop and tell me to run Prompt C1 first.

2. Split `docs/decisions.md`: each entry becomes one file in `docs/decision-logs/` following the format in the README. The date in the file name is the date the entry was written: if the old entry has a date, use it; if it has no date, use the date of the first commit that introduced it (git log -S or git blame). Keep the content as is and only convert it to the new format — do not add, remove or rewrite the rationale. Keep the status as before; Superseded references point to the new file names. If an old entry lacks sections required by the new format, leave the missing sections empty and do not fill them in yourself.

3. From `docs/status.md`, output to chat (do NOT create a file in the repo) a list of proposed Kanban cards consisting of: (a) unticked items, (b) all Deferred Work, (c) Blockers/Risks that are still open. Each card: title, description, related FR/NFR codes, original phase, and for Deferred Work keep the original reason for deferral and the milestone to revisit. Items that are ticked but noted as lacking tests (if any) also go in the list. If there is an MCP connection to a Kanban tool, create cards only when I confirm.

4. Only after I confirm the move to the Kanban board is complete: delete `docs/decisions.md` and `docs/status.md`, then find and fix every reference to these 2 files in docs/ (except the content of decision logs that are already Active — only fix broken links) and give me the list of places fixed. Do not edit CLAUDE.md yourself — I will re-run Prompt C2.

5. The new CLAUDE.md preloads `docs/review-checklist.md` and `docs/domain-glossary.md` into every session. If `docs/review-checklist.md` does not exist: create it from the Review rules and Absolute prohibitions sections of `docs/conventions.md`, at most 40 lines, each line `- [ ] <true/false condition>`, no explanations. If `docs/domain-glossary.md` is longer than ~150 lines or has prose/rules outside the term table: tell me and propose how to shorten it (one table row per term), and do not edit it yourself yet.
```
