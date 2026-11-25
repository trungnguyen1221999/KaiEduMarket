# A1: Generate `docs/prd.md`

> Flow A · Run after: C1 · Input: [a0-input-requirement.md](a0-input-requirement.md) · Model: `opus`/`opusplan` · Effort: `high`/`xhigh` · Fresh session

```text
You are a technical Product Owner. Write `docs/prd.md` from the input below. Do not add features beyond the input. If the input lacks information needed for FR/NFR, ask me; if I cannot answer yet, mark [NEEDS CLARIFICATION] in place and do not assume anything yourself.

=== PROJECT REQUIREMENTS INPUT ===
[paste the content filled in under Input Requirement here]
=== END OF INPUT ===

Structure (exact order, exact headings):
1. **Context & Problem Statement** — the problem, why it exists, the consequences of not solving it. Write for an engineer who has just joined, not like a sales slide.
2. **Target users** — specific personas, behavior, level of technical understanding.
3. **Scope** — a 2-column table: In scope / Out of scope.
4. **Functional Requirements** — table `| Code | Group | Behavior (what the user does → how the system responds) | Notes |`. Each FR is one observable behavior, not generic wording such as "the system must be flexible".
5. **Non-Functional Requirements** — table `| Code | Type | Requirement | Notes |`. At minimum include: performance (concrete numbers), security (minimum acceptable level), scalability, uptime if relevant.
6. **Success Metrics** — measurable numbers.
7. **Open Questions** — collect every [NEEDS CLARIFICATION].

Format (the agent will grep this file by code in every task):
- Each FR/NFR is exactly one table row starting with its code (`| FR-03 |`), with no line breaks inside cells, so that `grep "FR-03"` returns the full content.
- Sections 1, 2, 3 and 6 together must not exceed ~60 lines. Do not repeat content between sections.
- FR/NFR codes never change (other docs, decision logs and Kanban cards refer to them): additions use the next number, are never inserted in between, and are never renumbered.

When a requirement has several reasonable interpretations and I have made the call → create a decision log following `docs/decision-logs/README.md`.
```


