# A6: Generate `docs/conventions.md` + `docs/review-checklist.md`

> Flow A · Run after: A5 · Fill in by hand: Kanban tool + card code format · Model: `opus`/`opusplan` · Effort: `high`/`xhigh` · Fresh session
>
> Two files are produced: `review-checklist.md` is short and `@import`ed into CLAUDE.md for use after every task; `conventions.md` is detailed and the agent reads only the relevant section.

```text
Read the NFR table in `docs/prd.md` (reliability/quality), `docs/domain-glossary.md`, the Tech Stack and Modules sections of `docs/architecture.md`, and section 5 of `docs/ux.md`. Write 2 code-standard files that you will use to review yourself, specific enough to be applied mechanically.

Fill in by hand: the Kanban tool is [......], the card code format is [e.g. TEDU-123].

**File 1: `docs/conventions.md`** — only for the stack in architecture.md. Keep the numbered headings exactly; where backend and frontend differ, split into `### Backend` / `### Frontend`.
1. **Naming** — files, classes, functions, variables, DB tables/columns, API endpoints, git branches, commit messages; one correct and one incorrect example for each. Branches and commits MUST contain the card code (e.g. `feature/TEDU-123-student-registration`, `TEDU-123: add student registration API`). State the rule for converting names from the glossary Code column into class/variable/table names (PascalCase, camelCase, snake_case...).
2. **Directory structure** — the standard tree, what each layer contains, mapped to the Modules in architecture.md.
3. **Coding style** — rules that a formatter/linter/analyzer can enforce are recorded as tool configuration, not described in words.
4. **Error handling** — how to throw/catch, the error format returned by the API, silent failure is forbidden.
5. **Testing** — test naming, Arrange-Act-Assert, mocking strategy, minimum coverage for unit/integration/e2e proportionate to the reliability NFRs. Fixing a bug requires a test that reproduces it.
6. **Absolute prohibitions** — banned patterns (e.g. business logic in a controller, frontend calling the DB directly, business entity names that differ from the glossary...).
No more than ~250 lines.

**File 2: `docs/review-checklist.md`** — no more than 40 lines, each line `- [ ] <condition answerable true/false>`, used to self-check before reporting done. At minimum: no hardcoded secrets; no TODO without a card code; no leftover console.log/debug print; no arbitrary abbreviations; business names match the glossary; the diff contains only changes belonging to the current card; enough tests per conventions.md section 5; one line for each Absolute prohibition (details point back to conventions.md section 6). No explanations, no examples.

Do not copy process rules for the agent (Kanban, DoD, reporting) into these 2 files, since they are already in CLAUDE.md.
```
