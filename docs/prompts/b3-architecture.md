# B3: Reconstruct `docs/architecture.md`

> Flow B · Run after: B2 · Model: `opus` · Effort: `xhigh` · Fresh session

```text
Read `docs/_discovery/` files 01, 02, 04, 06, 08, 09, 10, 11, 12; `docs/prd.md` (FR and NFR tables only); `docs/domain-glossary.md`; `docs/decision-logs/README.md`. Directly open the startup/DI files, project files and entry points of the main modules to verify, do not just trust the discovery files. Write `docs/architecture.md` describing the architecture AS IT IS RUNNING; do not propose a new architecture. If an old architecture document exists, merge; where it differs from the code, the code is the current state and the old document is recorded as "original design" with [NEEDS CONFIRMATION].

Structure (keep the headings exactly):
1. **Architecture overview** — a few paragraphs + a mermaid diagram, drawn exactly as the code shows, including the ugly parts (frontend calling 2 backends directly, services reading each other's databases...).
2. **Tech Stack** — table `| Component | Actual version | Reason | Notes |`. The reason is recorded only when there is evidence (link to a reconstructed decision log); otherwise "original reason unknown". Mark components that are out of support/need an upgrade.
3. **Modules** — following the real code structure, each module gets one subsection `### Module: <CodeName>`, at most ~12 lines: responsibility, path, FR codes, glossary terms, dependencies (state clearly any circular dependency or layering violation).
4. **Security** — actual authn/authz, where permissions are checked, secret handling. Gaps go into section 7.
5. **Performance** — mechanisms in place (cache, index, async, queue) and the NFR figures if prd.md has them.
6. **Data model overview** — main entities, named per the glossary; where a table name differs from the standard term, record both.
7. **Risks & technical debt** — 2 groups: risks (could cause incidents) and debt (slows maintenance); each item one table row: description, location, severity, affected FR/NFR. List hotspots (changed often + no tests) and sensitive areas from the context input separately; this is where the agent must present a plan and wait for confirmation before changing anything.
8. **Agreed evolution direction (to-be)** — leave empty, or record only directions I have confirmed, each with a decision log. Kept separate so the agent does not confuse the future with the current state.

Format: no more than ~250 lines. The agent reads this file by section (`grep "Module: <Name>"`), so keep the `### Module: <CodeName>` headings exactly. Do not copy content from prd/glossary; cite only codes and names.

For each trace in 09-decision-traces.md that has enough data (clear change from what to what, and when) → create 1 reconstructed decision log (`reconstructed: true`) following `docs/decision-logs/README.md`. Do not create logs for anything that is only a guess.
```
