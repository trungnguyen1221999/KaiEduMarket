# Prompt kit for bootstrapping and reconstructing project documentation with Claude Code (v2.0)

> Applies to new projects (Flow A) and projects already in operation (Flow B), with work managed on a Kanban board.

**How to use:** open the repo of the project you want to document and work through the checklist below in order. Each file here is an independent prompt: copy the whole `text` block and paste it into Claude Code. **Run each prompt in a fresh session (or after `/clear`)**, and **commit each file as soon as its prompt finishes** before moving to the next prompt, because later prompts read the files produced by earlier ones. C1 and most of C2 need no prompt: copy them from templates/.

## Output documents (in the project repo)

| File | Question it answers | Notes |
| --- | --- | --- |
| `docs/prd.md` | What to build, for whom, and how success is measured | Source of truth for requirements. FR/NFR codes must not change midway, because Kanban cards and the decision log refer to them |
| `docs/domain-glossary.md` | What each business concept is called | The single mapping between UI display names and names in code |
| `docs/decision-logs/` | Why a choice was made at the time | One file per decision. Never edit the content of an old log, only change its status |
| `docs/architecture.md` | What it is built with and how modules are divided |  |
| `docs/ux.md` | What the interface looks like and how it behaves | Basis for the agent to generate consistent UI |
| `docs/deploy.md` | How to get it onto the real environment | The agent must read it before any build/deploy/release work |
| `docs/conventions.md` | How to write code | Detailed; the agent reads it by section |
| `docs/review-checklist.md` | What to self-check before reporting done | At most 40 lines, preloaded into every session via CLAUDE.md |
| `CLAUDE.md` (repo root) | The agent's rules of play | Copy from templates/CLAUDE.md. Forces the agent to read and follow the files above in every session |
| Kanban board (outside the repo) or `docs/status.md` (optional, created with A7) | What is in progress, what remains, what is deferred or blocked | If `docs/status.md` exists, it is the only place to track progress; do not use an external board in parallel |

- **Flow A, new project:** write the documents first, code later. The documents are the design; you decide the content.
- **Flow B, existing project:** the code comes first and the documents are reconstructed from it. They are an as-is description tagged with confidence levels, and a person who knows the system must review them before the agent treats them as law.

## Step 0: before running any prompt

### 0.1 Directory structure

```
<repo root>/
├── CLAUDE.md                ← must be at the repo root
└── docs/
    ├── prd.md
    ├── domain-glossary.md
    ├── architecture.md
    ├── ux.md
    ├── deploy.md
    ├── conventions.md
    ├── review-checklist.md
    └── decision-logs/
        ├── README.md        ← purpose, rules, logging threshold
        ├── _template.md     ← template for one decision
        └── YYYY-MM-DD-<slug>.md
```

`CLAUDE.md` must be at the repo root. If you put it in `docs/`, Claude Code will not load it automatically, and every constraint in it silently stops applying with no warning. Create the directories with:

```text
mkdir -p docs/decision-logs
```

For Flow B: if the repo already has `docs/`, keep using it, because all Flow B prompts read and merge rather than overwrite. If `CLAUDE.md` already exists, the C2 prompt will merge into it.

### 0.2 Model

Choose with `/model <alias>`. Write aliases rather than version names, because which version each alias points to depends on the provider and changes over time. To pin a model for the whole team, use `ANTHROPIC_DEFAULT_OPUS_MODEL` / `ANTHROPIC_DEFAULT_SONNET_MODEL`. Details: https://code.claude.com/docs/en/model-config.

| Task | Model | Why |
| --- | --- | --- |
| Flow A (A1–A7) | `opus` or `opusplan` | These are foundational decisions; a mistake here drags everything after it off course |
| C1 / C2 | C1 needs no model; C2 uses `sonnet` | Only copies templates, fills blanks and merges |
| Flow B (B0–B7) | `opus`; for large repos consider `opus[1m]` or `fable` | Must read many files and infer intent from code |
| Implementing one Kanban card following an existing pattern | `sonnet` (or leave `opusplan`) | Only needs to execute to standard |
| Fixing a bug once the cause is clear | `sonnet` |  |
| Boilerplate tests, bulk file operations | `haiku` | Mechanical work |
| Hard debugging, work that raises architecture decisions | `opus` (`fable` for long investigations) |  |
| Production deploy/release | `opus` | Mistakes have real consequences |

### 0.3 Effort (`/effort <level>`)

- Flow A: `high` or `xhigh`.
- Flow B: `xhigh`, especially for B0 and B2.
- Implementing one card: `high`; purely repetitive work can go down to `medium`.
- Handing over several cards in a row: consider `ultracode`, but only when the cards are clearly separated and have acceptance criteria. The agent must still report and meet the DoD for each card.
- Hard debugging: `xhigh`; if still stuck, try `max`. Haiku does not support effort.

## Flow A: new project (checklist, in order)

- [ ] 0\. Step 0 above: `mkdir -p docs/decision-logs`, choose model/effort
- [ ] 1\. C1: copy the `docs/decision-logs/` template
- [ ] 2\. Fill in the Input Requirement, then run A1: `docs/prd.md`
- [ ] 3\. A2: `docs/domain-glossary.md`
- [ ] 4\. A3: `docs/architecture.md`
- [ ] 5\. A4: `docs/ux.md`
- [ ] 6\. A5: `docs/deploy.md`
- [ ] 7\. A6: `docs/conventions.md` + `docs/review-checklist.md`
- [ ] 8\. C2: `CLAUDE.md`: copy the template, fill in the 4 blanks yourself, delete section 12
- [ ] 9\. (optional) A7: initial backlog in `docs/status.md` + Kanban board

## Flow B: existing project (checklist, in order)

Read the Flow B principles before running. Do all the work on a separate branch (for example `docs/bootstrap`) and merge only after the person who knows the system has reviewed it.

- [ ] 0\. Step 0 above, create the `docs/bootstrap` branch
- [ ] 1\. Fill in the context input
- [ ] 2\. C1: copy the `docs/decision-logs/` template
- [ ] 3\. B0: scan the codebase → **STOP**, answer the open questions in `docs/_discovery/12-open-questions.md`, then commit
- [ ] 4\. B1: `docs/domain-glossary.md` (glossary comes before the PRD)
- [ ] 5\. B2: `docs/prd.md`
- [ ] 6\. B3: `docs/architecture.md`
- [ ] 7\. B4: `docs/ux.md`
- [ ] 8\. B5: `docs/deploy.md`
- [ ] 9\. B6: `docs/conventions.md` + `docs/review-checklist.md`
- [ ] 10\. C2: `CLAUDE.md`, choose the "existing project" type
- [ ] 11\. B7: close out the reconstruction

Reliability of the reconstructed files, from highest to lowest: deploy, architecture → conventions → glossary → ux → prd. Review time should be inversely proportional to reliability, meaning the PRD needs the most careful review.

## Token and prompt-caching optimization (v2.1)

The biggest cost is not the prompts that generate the documents (they run once) but **the agent reading the documents before every task** over the life of the project. The prompt kit is designed to reduce that cost:

- **Preload via CLAUDE.md:** `domain-glossary.md` and `review-checklist.md` are pulled in with `@import`. Every task needs these two files, so they sit in the prefix (system prompt + CLAUDE.md) that the prompt cache reuses across sessions. If the agent had to Read them at the start of each task, every session would write the cache again from scratch. That is why these two files have strict size limits (glossary under \~150 lines, checklist at most 40 lines).
- **Read by section:** each FR/NFR is a single table row starting with its code, so `grep "FR-03"` replaces reading the whole PRD; modules in architecture have the fixed heading `### Module: <Name>`; flows in ux have the heading `### Flow: <Name>`.
- **Length limits** on each file; no copying content between files; the agent's behavior rules live only in CLAUDE.md and are not repeated in docs/.
- **Stable CLAUDE.md:** it contains no dates or task status, so the cache can hit across sessions. Editing the `@import`ed files loses the cache once in the next session, which is acceptable.
- **Static templates** for the fixed parts (decision-logs, CLAUDE.md) instead of letting the model copy them out.
- **Flow B:** discovery is split into one file per section, later steps read only the files they need; B7 uses grep instead of reading all of docs/.
- **One fresh session per prompt:** running A1→A7 back to back in one session bloats the context, and every tool call has to resend the entire history.

## Projects already using the v1.0 kit

Run C1 → the v1.0-to-v2.0 migration prompt → C2.

## Changes from v1.0

| Item | v1.0 | v2.0 |
| --- | --- | --- |
| Scope | New projects only | Adds Flow B for projects already in operation |
| Decision log | One `docs/decisions.md` file | `docs/decision-logs/` directory, one file per decision `YYYY-MM-DD-<slug>.md` |
| Progress tracking | `docs/status.md` | `status.md` removed, progress lives on the Kanban board; or recreate `docs/status.md` with A7 as a Markdown Kanban table (optional) |
| Shared prompts | None | C1 (decision-logs) and C2 (CLAUDE.md) |
| Model | Hard-coded version names | Written as aliases |
| Token optimization (v2.1) | None | Static templates for C1/C2, separate `review-checklist.md`, glossary and checklist preloaded via `@import`, read by section, length limits, discovery split into files |

Once the v1.0-style `status.md` is gone, three things need a new home (if you use the `docs/status.md` from A7, they live in that file):

- **Task source** becomes Kanban cards, and every task the agent works on must be tied to a card code.
- **Deferred Work and Blockers** become new cards or cards flagged as blocked. The agent must list them at the end of each task's report.
- **The continuation point between sessions** relies on the card, the card's git branch and the PR description.

A weakness to be aware of: the Kanban board lives outside the repo. If Claude Code is not connected to the Kanban tool through MCP, you have to paste card contents into the prompt, and the agent can only list the cards that need to be created. Connect MCP if the tool supports it.
