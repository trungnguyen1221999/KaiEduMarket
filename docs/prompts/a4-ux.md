# A4: Generate `docs/ux.md`

> Flow A · Run after: A3 · Model: `opus`/`opusplan` · Effort: `high`/`xhigh` · Fresh session

```text
Read `docs/prd.md` (Target users, FR), `docs/domain-glossary.md`, and in `docs/architecture.md` only the frontend part of the Tech Stack. Write `docs/ux.md`: the basis for you to generate consistent UI when implementing. Every label, screen name and state name uses exactly the Display column of the glossary. If there is no brand guideline, propose a baseline based on the personas and mark it [PROPOSED - NEEDS REVIEW].

Structure (keep the numbered headings exactly):
1. **Design principles** — 3-5 principles tied to the personas (e.g. non-technical users → few steps, avoid jargon). Do not write generic statements such as "beautiful and easy to use".
2. **Information Architecture** — navigation tree; for each screen: name per the glossary + FR code.
3. **Main flows** — each flow gets one subsection `### Flow: <Name>`: the steps; loading/empty/error/success states are mandatory.
4. **Design tokens** — table: colors (primary/secondary/success/warning/error), typography scale, spacing scale, breakpoints.
5. **Component patterns** — form, table, modal, toast, empty state, skeleton: default behavior, when to use which.
6. **Minimum accessibility** — contrast, keyboard, input labels, alt text. State only the minimum level; do not copy the WCAG checklist.
7. **Tone of voice** — form of address, level of formality, language; applies to labels, error messages, system messages.
8. **Responsive** — minimum behavior per breakpoint if multiple platforms are needed.

Format: no more than ~250 lines, prefer tables and bullets. When building UI, the agent reads only sections 4, 5 and the relevant flow, so each section must stand on its own. Do not copy behavior rules for the agent (they are already in CLAUDE.md).

Display terms not yet in the glossary → add them to the glossary first. Significant choices (UI library, base design system) → decision log.
```
