# B2: Reconstruct `docs/prd.md`

> Flow B · Run after: B1 · Model: `opus` · Effort: `xhigh` · Fresh session · This is the least reliable file and needs the most careful review.

```text
Read `docs/_discovery/03-capabilities.md`, `12-open-questions.md` (including the answers), `docs/domain-glossary.md`, and old requirements documents if any. Write `docs/prd.md` describing WHAT THE SYSTEM CURRENTLY DOES (as-is), not what it should do. If a prd.md or old requirements document already exists, merge; where an old document describes a feature the code lacks (or vice versa), record both and tag [NEEDS CONFIRMATION].

From code you can infer only behavior, not business intent, personas or success metrics. Take those from the context input and the answers in 12-open-questions.md; if missing, [NEEDS CONFIRMATION], do not invent. Business nouns use exactly the glossary.

Structure (keep the order and headings the same as the PRD of a new project):
1. **Context & Problem Statement** — from the context input; add "Operating status": since when it has been running (per git log), whom it currently serves.
2. **Target users** — roles taken from the authorization code (role, policy, permission) [FROM CODE]; behavior and level of technical understanding from the input, [NEEDS CONFIRMATION] if missing.
3. **Scope** — 2 columns: "The system does" / "The system does not do" (things users assume the system does but it does not, or that are done manually outside the system).
4. **Functional Requirements** — table `| Code | Module | Behavior | Location in code | Source |`, grouped by module. Every item in 03-capabilities.md must map to at least 1 FR, or be recorded as purely technical (health check, cleanup job...). Behavior that looks like a bug is recorded exactly as the code does it and tagged [NEEDS CONFIRMATION - suspected bug]; do not "fix" it in the description.
5. **Non-Functional Requirements** — table `| Code | Type | Requirement | Location in code | Source |`, taken from evidence in code/config: timeout, rate limit, cache TTL, retry, connection pool, CORS, cookie, password policy, token lifetime... Committed figures (latency, uptime) that are not in the code are [NEEDS CONFIRMATION]; do not set them yourself.
6. **Success Metrics** — from the input; [NEEDS CONFIRMATION] if missing.
7. **Dead or suspected-dead features** — code that remains but has no entry point (unregistered route, long-disabled flag, table nobody writes). Keep separate, do not assign FR codes.
8. **Open Questions** — collect every [NEEDS CONFIRMATION] in the file.

Format (the agent will grep this file by code in every task):
- Each FR/NFR is exactly one table row starting with its code (`| FR-03 |`), with no line breaks inside cells.
- Sections 1, 2, 3 and 6 together must not exceed ~60 lines.
- FR/NFR codes once assigned never change: additions use the next number and are never inserted in between.
```
