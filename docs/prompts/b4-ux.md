# B4: Reconstruct `docs/ux.md`

> Flow B · Run after: B3 · Model: `opus` · Effort: `xhigh` · Fresh session

```text
Read `docs/_discovery/03-capabilities.md` (only the `## Frontend` part), `05-vocabulary.md`, `10-anomalies.md`, `12-open-questions.md`; `docs/prd.md` (Target users, FR table); `docs/domain-glossary.md`; the frontend part of the Tech Stack in `docs/architecture.md`. Then read the frontend code directly: theme/design token files (CSS variables, Tailwind config, UI library theme), shared components, layouts, i18n files, and 3-5 representative screens. Write `docs/ux.md` recording the interface system that exists, so new or modified screens look and behave like the rest; do not redesign. If the system has no frontend (API only), say so clearly, do only section 3 (flows + returned errors) and section 7 (API error messages), then stop.

Structure (keep the numbered headings exactly):
1. **Design principles** — inferred from the current UI and personas; tag [INFERRED] so I can review.
2. **Information Architecture** — the real navigation tree (from the router/menu); for each screen: name per the glossary + FR code.
3. **Main flows** — each flow gets one subsection `### Flow: <Name>`: the steps, and the loading/empty/error/success states that EXIST. Any missing state goes into section 9; do not describe it as if it exists.
4. **Design tokens** — table of real values from the code (colors, fonts, spacing, breakpoints). Where one role has several values, the standard value is the one in the theme/token file; mismatched hardcoded values go into section 9. If there is no central token file, say so and propose a baseline from the most common values, marked [PROPOSED - NEEDS REVIEW].
5. **Component patterns** — a table of shared components (name, path, when to use) and recurring patterns (form, table, modal, toast, empty state, skeleton). New screens MUST use existing components; if 2 components do the same job, record which is the standard for new code.
6. **Accessibility** — the level that actually exists; gaps go into section 9.
7. **Tone of voice** — derived from the text in the i18n files (form of address, level of formality).
8. **Responsive** — real behavior per breakpoint in the code.
9. **UX gaps** — deviations from the standard or missing states, each line with its location. This is raw material for creating cards; do not fix right away.

Format: no more than ~250 lines, prefer tables. When building UI, the agent reads only sections 4, 5 and the relevant flow, so each section must stand on its own. Do not copy behavior rules for the agent (already in CLAUDE.md).
```
