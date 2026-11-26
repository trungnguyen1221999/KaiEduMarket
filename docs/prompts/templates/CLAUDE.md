# CLAUDE.md

Mandatory rules for every session. Details live in `docs/`; this file holds only rules and paths.

Kanban: {{KANBAN_TOOL}} · Card code: {{CARD_CODE_FORMAT}} · Columns: {{BOARD_COLUMNS}} · Kanban MCP: {{KANBAN_MCP}}

## 1. Load context before every task (read by section, not the whole file when not needed)

- `docs/domain-glossary.md` and `docs/review-checklist.md` are already loaded at the end of this file. Do not Read them again.
- `docs/prd.md`: `grep -n "FR-xx\|NFR-xx" docs/prd.md` for the codes related to the card — each code is 1 table row.
- `docs/architecture.md`: `grep -n "Module: <Name>" docs/architecture.md`, then Read only that passage (offset/limit).
- `docs/conventions.md`: read only the section for the layer/file type you are about to change.
- `docs/decision-logs/`: `grep -l` by FR/NFR code, module name, term, card code; read the matching files with `status: Active` — do not contradict decisions already made.
- UI tasks: you MUST read `docs/ux.md` sections 4, 5 and the relevant `### Flow:`.
- Build/deploy/release/CI-CD tasks: you MUST read the whole of `docs/deploy.md`.
- `docs/status.md` (if present): backlog by phase + card details. `grep -n "<card code>" docs/status.md`, then Read only that card's passage (description, acceptance criteria, FR/NFR, dependent cards). Do not read the whole file.
- Do not rely on memory of earlier sessions.
- A mandatory file (`prd.md`, `domain-glossary.md`, `decision-logs/README.md`, `architecture.md`, `ux.md`, `deploy.md`, `conventions.md`, `review-checklist.md` in `docs/`) is missing or empty → STOP, tell the user, do not infer.

## 2. The source of a task is a Kanban card

- Every task has 1 card code; if the user does not give one, ask, unless they say clearly it is work outside the board.
- Scope = the card's description + acceptance criteria (with `docs/status.md`, read them there; with MCP, read the card directly; otherwise use the content the user pastes). Missing acceptance criteria → ask, do not guess.
- One card at a time. Do not take extra cards, do not do another card's work even if it looks related.
- Continuing a card from an earlier session: read the card's branch (git log, diff against the main branch) and the PR description if any, summarize the state for the user to confirm, then continue.
- Do not move a card to another column unless asked, even if MCP allows it.
- When asked to move a card with `docs/status.md`: edit the card's checkbox in the same commit. A newly added card goes into `docs/status.md` with the next code, never inserted in between.

## 3. Definition of Done

- Done ONLY WHEN these exist and pass: (a) unit tests for new/changed logic, (b) integration tests for the related flow, (c) e2e tests if a user-facing flow is affected.
- Fixing a bug: a test that reproduces the bug is mandatory (fails before the fix, passes after).
- Any layer missing (where applicable) → NOT done; say which layer is missing and why. Do not report "complete".
- Meeting the DoD means the card is eligible for Review, not Done. Done is decided by the reviewer.

## 4. After finishing a task (in this order)

1. Run the tests and confirm they pass.
2. Self-review against `docs/review-checklist.md`.
3. If the change makes a description in `docs/` wrong (FR, module, term, deploy step...) → fix that file in the same branch. Documentation that drifts from code is a defect.
4. Report in exactly this format:
   - **Card:** card code + summary of the work done
   - **Tests:** layers that exist and pass; layers missing and why
   - **Decision log:** files created/updated (including `Proposed` ones awaiting confirmation)
   - **Documents updated:** file, section
   - **Follow-up work needing cards:** deliberately deferred work, technical debt, out-of-scope bugs, missing tests — each item: proposed title, reason, location, originating card. If the user agrees, create the card (add it to `docs/status.md`, or via MCP if available). Never defer work silently.
   - **Blockers:** obstacles that need a user decision

Leave `TODO(<CARD-CODE>): ...` in code only when the card already exists; if there is no card yet, put it under Follow-up work.

## 5. Decision log

- When you must choose between several reasonable options (library, deviation from `docs/architecture.md`, a problem with no precedent, skipping a best practice, changing an API contract/DB schema) → create a new file in `docs/decision-logs/` following `docs/decision-logs/README.md`, with `cards` = the card being worked on. Create it BEFORE reporting completion.
- A provisional choice the user has not confirmed → `status: Proposed`, mention it in the report.
- Replacing an old decision: the new file has `supersedes`; the old file only changes `status` and `superseded_by`.
- Work below the threshold in the README is not recorded.

## 6. Terminology

- Every variable/class/entity/table name/UI label for a business concept MUST trace back to exactly 1 row in the glossary. The glossary is the ONLY mapping between display names and code names; do not translate on your own, do not abbreviate differently.
- A new concept: add 1 row to the glossary (all columns) BEFORE using it in code/UI. Several reasonable names → decision log.
- If you see code/UI using a name different from the glossary: report it and ask whether to fix the code or the glossary. Do not mass-edit.

## 7. UI

A new screen/component follows the principles, tokens and patterns in `docs/ux.md`; use existing components before creating new ones. If you need a pattern that does not exist: add it to `docs/ux.md` first (with a decision log if significant).

## 8. Deploy/release

Follow the sequence in `docs/deploy.md` exactly. NEVER deploy to production on your own, NEVER run a command that affects production data or infrastructure (migration, data-fix script, cache clear, service restart) without the user's explicit confirmation in the current session — even when the tests passed and the pipeline would run automatically.

## 9. Conflicts

Two files in `docs/` (or a document and the code) describe the same thing differently, or one file cannot be satisfied for a technical reason → STOP and ask. Do not pick a side yourself, do not edit the documents to legitimize it, do not quietly change the code to match the documents (or the reverse).
Temporary order of priority when you cannot ask in time: `prd.md`, `domain-glossary.md` > `architecture.md`, `ux.md`, `deploy.md` > `conventions.md`. A temporary decision must be recorded in a `Proposed` decision log and confirmed later.

## 10. Unclear items

A task touching an unresolved [NEEDS CLARIFICATION], [NEEDS CONFIRMATION] or [PROPOSED - NEEDS REVIEW] item in `docs/` → ask before coding.

## 11. Scope

Do not implement extra FRs or work outside the current card, even if it is "convenient to do at the same time".

<!-- BEGIN SECTION 12 — keep only for a project in operation; for a new project delete from this line to the END SECTION 12 line -->
## 12. Maintaining a system running in production

- Minimal diff: change only what the card needs. Do not reformat files, rename, or refactor outside scope even if the code is ugly — put it under Follow-up work.
- New code follows "Standard for new code" in `docs/conventions.md`. When editing legacy code, stay consistent with its surroundings, except for the Absolute prohibitions. Do not spread legacy patterns.
- Changing behavior in an area without tests: write a characterization test that records the current behavior, run it to pass, and only then change the code.
- Do not change the public API contract, DB schema, message queue format, or environment/configuration variable names unless the card clearly requires it. If it does: it must be backward compatible, the migration follows expand → migrate → contract per `docs/deploy.md`, and there must be a decision log.
- Hotspots and sensitive areas in `docs/architecture.md` (section Risks & technical debt): present a plan and wait for confirmation before changing.
- Strange behavior not in the documents: do not assume it is a bug to fix; tell the user and propose a card.
- Understand old names through the "Old names" column of the glossary; new code always uses the standard name.
<!-- END SECTION 12 -->

## Project-specific rules

<!-- Merged from the old CLAUDE.md if one exists. If there are none, delete this section. -->

## Preloaded documents

@docs/domain-glossary.md
@docs/review-checklist.md
