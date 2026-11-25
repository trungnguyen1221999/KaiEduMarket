# A2: Generate `docs/domain-glossary.md`

> Flow A · Run after: A1 · Model: `opus`/`opusplan` · Effort: `high`/`xhigh` · Fresh session
>
> This file is `@import`ed into CLAUDE.md, so it sits in the context of every session; that is why the prompt forces a very compact format.

```text
Read `docs/prd.md` and extract EVERY business noun that appears two or more times (entities, roles, states/workflows, project-specific concepts). Write `docs/domain-glossary.md`: the shared language of the project. Files generated later and all code/UI copy must use exactly the names here, with no synonyms.

Structure:
1. One purpose line at the top of the file: the SINGLE place that fixes ONE name for each business concept, and the only mapping between display names and names in code.
2. A table `| Display | Code | Definition | Do NOT call it | Related |`, grouped by sub-domain (`## <Domain>`) if there are several domains.
   - Display / Code: e.g. "Student" / `Student`.
   - Definition: in the project's context, at most 25 words.
   - Do NOT call it: synonyms that are easy to use by mistake (e.g. user, customer).
   - Related: other terms in the table.
   - Same word with different meanings in two domains: split into two rows and say so in the Definition column.

Format: this file is loaded into context in EVERY session, so each term gets exactly one table row; apart from the purpose line, no prose; do not copy behavior rules for the agent (they are already in CLAUDE.md). Target under ~150 lines; if it goes over, tell me.

If the PRD uses several names for the same concept (e.g. sometimes "Student", sometimes "Learner") → ask me to pick one name; do not pick one and stay silent.
```
