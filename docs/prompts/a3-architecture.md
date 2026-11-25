# A3: Generate `docs/architecture.md`

> Flow A · Run after: A2 · Model: `opus`/`opusplan` · Effort: `high`/`xhigh` · Fresh session

```text
Read `docs/prd.md`, `docs/domain-glossary.md`, `docs/decision-logs/README.md`. Write `docs/architecture.md`. The architecture must solve exactly the FR/NFR in prd.md and fit the real constraints already stated (team size, deadline, technical constraints), not an "ideal" architecture. Module, entity and table names use exactly the Code column of the glossary.

Structure (keep the headings exactly):
1. **Architecture overview** — a few paragraphs + 1 mermaid diagram: main components, data flow.
2. **Tech Stack** — table `| Component | Choice | Reason (tied to NFR) | Decision log |`. A choice with no reason tied to an NFR does not go in.
3. **Modules** — each module gets one subsection `### Module: <CodeName>`, at most ~12 lines: responsibility, FRs it owns, glossary terms, dependencies.
4. **Security** — authn/authz, secret handling, default threats to defend against (injection, IDOR, rate limiting...), mapped to the security NFRs.
5. **Performance** — targets from the NFRs and how they are met (cache, index, async...).
6. **Data model overview** — main entities and relationships (mermaid erDiagram or a table), no field lists. Purely technical names not in the glossary are marked "internal technical name".
7. **Technical risks** — trade-offs, risks at scale, and every FR/NFR the architecture cannot satisfy (do not skip them silently).

Format: no more than ~250 lines. The agent reads this file by section (`grep "Module: <Name>"`), so keep the `### Module: <CodeName>` headings exactly. Do not copy content from prd/glossary; cite only FR/NFR codes and term names.

For every important choice that has a reasonable alternative (database, framework, auth, architecture style, hosting...): create one decision log following `docs/decision-logs/README.md`; architecture.md records only the decision + a link, not the rationale. If the glossary lacks a term needed to name a business entity/module → add it to the glossary first.
```
