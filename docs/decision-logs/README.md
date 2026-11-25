# Decision logs

For looking up "why was it chosen that way back then". NOT for tracking progress (that is the job of the Kanban board or `docs/status.md`) and NOT for describing the current architecture (that is the job of `docs/architecture.md`). One file per decision.

## File name: `YYYY-MM-DD-<slug>.md`

- `YYYY-MM-DD` = the date the log is written (the date the file is created), never backdated. If the actual decision date is different (e.g. a log reconstructed from git history), record it in `decided_on`.
- `<slug>`: kebab-case, English, at most ~6 words, describing the content of the decision (e.g. `2026-09-24-choose-postgresql-as-primary-database.md`). Generic slugs are forbidden: `update`, `fix`, `decision-1`.
- Several decisions on the same day: one file per decision, told apart by slug.
- Do NOT rename a file after it has been merged (other files and Kanban cards link to it).

## Format

Copy `_template.md`. What each section means:

- **Context**: the problem that needed a decision, and why it had to be decided at that time.
- **Options considered**: including rejected options and why they were rejected.
- **Decision**: what was chosen, in one sentence.
- **Rationale**: tied to specific NFRs/constraints in `docs/prd.md` or `docs/architecture.md` where they exist.
- **Trade-offs / consequences**: what is lost, what risks it carries.
- **Evidence**: mandatory for reconstructed logs (commit hash, PR link, file path, old documents); a regular log may leave it empty.

## Status

- `Proposed`: the agent chose it provisionally so as not to get stuck, and the user has not confirmed it. Must become `Active` or `Deprecated` before merge.
- `Active`: currently in force.
- `Superseded`: replaced by another decision (has `superseded_by`).
- `Deprecated`: no longer applies, with no replacement decision.

## Superseding a decision

Do not delete files, and do not edit the content of a decision that is already `Active`. Create a new file with `supersedes`; in the old file only change `status: Superseded` and `superseded_by`. The only exception: fixing typos and broken links.

## Reconstructed logs (`reconstructed: true`)

Only create one when there is evidence that a decision once existed. The rationale records only what the evidence says; if there is none, write "Unknown — needs confirmation from someone who knows the history". The Evidence section must not be empty.

## When to record

MUST record: choosing a main technology/library; changing the architecture; changing an agreed convention; choosing the standard name for a concept that has several names; choosing a solution when several reasonable ones exist; skipping a best practice for practical reasons; changing a public API contract or the DB schema.
Do NOT record: variable names, code formatting, minor details that affect no one else.

## Lookup (no hand-maintained index)

```bash
ls docs/decision-logs                                # chronological
grep -l "status: Active" docs/decision-logs/*.md     # currently in force
grep -l "FR-03" docs/decision-logs/*.md              # by FR/NFR, module, term
grep -l "TEDU-123" docs/decision-logs/*.md           # by card code
```