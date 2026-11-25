# B6: Reconstruct `docs/conventions.md` + `docs/review-checklist.md`

> Flow B · Run after: B5 · Fill in by hand: Kanban tool + card code format · Model: `opus` · Effort: `xhigh` · Fresh session
>
> Two files are produced: `review-checklist.md` is short and `@import`ed into CLAUDE.md for use after every task; `conventions.md` is detailed and the agent reads only the relevant section.

```text
Read `docs/_discovery/06-code-patterns.md`, `07-tests.md`; `docs/domain-glossary.md`; the Tech Stack and Modules sections of `docs/architecture.md`; section 5 of `docs/ux.md`. Directly open enough sample files in each layer to verify the patterns, do not just trust the discovery figures. Read the existing linter/formatter/analyzer configuration (.editorconfig, eslint, prettier, Directory.Build.props, analyzer rules...). Write 2 code-standard files for the agent to review itself, specific enough to be answered true/false mechanically.

Fill in by hand: the Kanban tool is [......], the card code format is [e.g. TEDU-123].

Existing code is usually inconsistent, so keep these separate and do not mix them:
- **Standard for new code** — mandatory for NEW files, classes, functions, endpoints, screens. Default to the majority pattern (with figures); choose something other than the majority only when I confirm, and there must be a decision log.
- **Accepted legacy variants** — minority patterns that exist, with locations. Do not spread them to new code; when editing legacy code, stay consistent with its surroundings except for the Absolute prohibitions; do not migrate legacy to the new standard on your own while working on another card.

**File 1: `docs/conventions.md`** — keep the numbered headings exactly; split each section into `### Standard` / `### Legacy` where applicable.
1. **Naming** — files, classes, methods, variables, tables/columns, API endpoints, git branches, commit messages. Branches and commits MUST contain the card code. Business names trace back to the glossary Code column. Correct/incorrect examples come from the current code itself.
2. **Directory structure** — the real tree, and the rule for where to put a new file.
3. **Coding style** — if linter/formatter configuration already exists, reference that configuration instead of copying it in words; if not, record it at the end of the file in a section "Work needing cards" and do not add configuration yourself.
4. **Error handling** — how it is done now, the standard for new code, silent failure is forbidden.
5. **Testing** — per the existing framework, plus 2 maintenance rules: (a) fixing a bug requires a test that reproduces it, failing before and passing after; (b) changing behavior in an area with no tests requires writing a characterization test BEFORE the change. Set coverage levels for new and modified code, not for the whole repo, because a goal that cannot be reached will be ignored.
6. **Absolute prohibitions** — apply to new code and when editing old code; including: do not spread legacy patterns, do not mass-rename to match the glossary outside a refactor card.
No more than ~250 lines.

**File 2: `docs/review-checklist.md`** — no more than 40 lines, each line `- [ ] <true/false condition>`, no explanations, no examples. At minimum: the diff contains only changes belonging to the card (no reformatting whole files, no renaming, no refactoring outside scope); no change to the public API contract, DB schema, message format or environment variable names when the card does not ask for it; new code follows the Standard, not the Legacy; a bug-reproducing test / characterization test exists where applicable; no TODO without a card code; no leftover debug logs; no hardcoded secrets; business names match the glossary; one line for each Absolute prohibition (details point back to conventions.md section 6).

Do not copy process rules for the agent (Kanban, DoD, reporting) into these 2 files, since they are already in CLAUDE.md.
```
