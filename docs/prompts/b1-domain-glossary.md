# B1: Reconstruct `docs/domain-glossary.md`

> Flow B · Run after: B0 (open questions answered) · Model: `opus` · Effort: `xhigh` · Fresh session
>
> Unlike Flow A, here the glossary comes before the PRD. For a running project the names already exist in code, DB and UI, so the job is to record the names in use and point out the mismatches.
>
> The glossary is `@import`ed into CLAUDE.md (it sits in the context of every session), so the "terminology debt" list (long, used only to create cards) is written to a separate temporary file, not kept in the glossary.

```text
Read `docs/_discovery/04-data-model.md`, `05-vocabulary.md`, `12-open-questions.md` (including the answers), `docs/decision-logs/README.md`, and old documents if any. Write `docs/domain-glossary.md` for the running system: record the names in use, fix the standard names, and list the mismatches. Do NOT rename anything in the code. If `docs/domain-glossary.md` already exists, merge; do not overwrite.

**File 1: `docs/domain-glossary.md`**
1. One purpose line at the top of the file: the SINGLE place that fixes ONE name for each business concept, applying to NEW code and UI; the only mapping between display names and code names. If the system has i18n/resource files, add 1 line: the i18n file holds the actual display text, the glossary fixes the name, and the two must match.
2. A table `| Display | Code | Definition | Do NOT call it | Old names | Related |`, grouped by sub-domain (`## <Domain>`) if any.
   - Code: take the name most commonly used in the code, not a "nicer" name you invent (renaming is a refactor with real cost and needs its own card and decision log).
   - Definition: per the behavior the code shows, at most 25 words, with a [FROM CODE]/[INFERRED]/[NEEDS CONFIRMATION] label.
   - Do NOT call it: synonyms that are forbidden in new code/UI.
   - Old names: other names that still exist in code/DB/UI for the same concept (names only, no locations). This column helps the agent read old code without spreading the old names.
   - Same word with different meanings in 2 domains: split into rows and say so.
Format: exactly one table row per term, no prose apart from the purpose line, do not copy behavior rules for the agent (already in CLAUDE.md). Target under ~150 lines; if it goes over, tell me.

**File 2: `docs/_discovery/13-terminology-debt.md`** (temporary file, B7 converts it into Kanban cards) — each line: location, name in use, standard name, impact level (internal to code only / exposed in public API / exposed in UI / DB table or column name).

If the same concept has several names and the standard name cannot be determined (used equally, or the most common name has the wrong meaning) → ask me; do not choose yourself. Every time I fix a standard name that differs from the most common name in the code → create a decision log.
```
