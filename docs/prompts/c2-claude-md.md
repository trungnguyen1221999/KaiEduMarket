# C2: Generate `CLAUDE.md`

> Shared by both flows, run after all files in `docs/` exist (including `review-checklist.md` produced by A6/B6) · Model: `sonnet` is enough (it only fills in and merges) · Effort: `medium`
>
> The rules in `CLAUDE.md` are fixed text, already provided in [templates/CLAUDE.md](templates/CLAUDE.md). Copy the template and edit only the blanks; do not let the model rewrite the whole file, because rewriting both costs output tokens and may distort the wording of the rules.

## How to run

**Step 1: copy the template** (at the repo root, `<KIT>` is the `docs/prompts` directory of the prompt kit):

```text
# Repo has NO CLAUDE.md yet:
cp <KIT>/templates/CLAUDE.md CLAUDE.md
# Repo ALREADY has a CLAUDE.md (needs merging):
cp <KIT>/templates/CLAUDE.md CLAUDE.v2.md
```

**Step 2:** new project with no old CLAUDE.md: fill in the 4 `{{...}}` placeholders on the first lines of the file and delete the section 12 block, and you are done; no prompt needed. For the other cases, paste the following prompt:

```text
=== MANUAL INFORMATION ===
- Project type: [New project | Project in operation]
- Kanban tool: [Jira | Linear | GitHub Projects | Trello | ...]
- Card code format: [e.g. TEDU-123]
- Board columns: [e.g. Backlog → To Do → In Progress → Review → Done]
- MCP to the Kanban tool: [Yes — server name | Not yet]
=== END ===

Task: complete CLAUDE.md from the template that was already copied. Use only Edit on the places that need to change; do NOT rewrite the whole file, do NOT rephrase the existing rules.

1. Working file: `CLAUDE.v2.md` if it exists, otherwise `CLAUDE.md` (at the repo root).
2. Replace the 4 `{{...}}` placeholders at the top of the file with the information above.
3. Type "New project": delete the block from `<!-- BEGIN SECTION 12` to `<!-- END SECTION 12 -->`. Type "Project in operation": keep the content of section 12 and delete only the 2 marker comment lines.
4. Check with `ls` (do not Read the contents) that the 8 mandatory files named in section 1 all exist in `docs/`. If any is missing, tell me.
5. If `CLAUDE.v2.md` exists (meaning an old CLAUDE.md already exists): read the old CLAUDE.md and split its rules into 3 groups: (a) already in the template → drop; (b) still correct and not yet covered → copy into the "Project-specific rules" section, written concisely as pointers; (c) conflicts with the template → list them for me to choose, do not drop them yourself. After I have chosen: overwrite `CLAUDE.md` with the content of `CLAUDE.v2.md`, then delete `CLAUDE.v2.md`.
6. If the "Project-specific rules" section is still empty, delete that whole section heading.
7. Report the line count of CLAUDE.md. If it exceeds 200 lines, propose what to move down into docs/.
```

## Why the template is written this way (token and cache optimization)

- `docs/domain-glossary.md` and `docs/review-checklist.md` are loaded with `@import` at the end of CLAUDE.md. Every task needs these 2 files, so they sit in the prefix that the prompt cache reuses **across sessions**. If the agent had to Read them at the start of each task, every session would write the cache again from scratch, and would also spend extra tool calls.
- Other files are read only by section (grep FR codes, `Module: <Name>`) so the whole file is not loaded into context.
- CLAUDE.md contains no dates or task status. Only stable content can get a cache hit across sessions.
