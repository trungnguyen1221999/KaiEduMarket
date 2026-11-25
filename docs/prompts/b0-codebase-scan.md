# B0: Scan the codebase → `docs/_discovery/`

> Flow B · Run after: C1 · Input: [b-input-context.md](b-input-context.md) · Model: `opus` (large repo: `opus[1m]`/`fable`) · Effort: `xhigh` · Fresh session
>
> The scan results are written as **one file per section** (`01-…` to `12-…`) so B1–B7 read only the section they need. If merged into one large file, every step would have to read the whole file.
>
> **You must STOP after this step.** Read the scan, write your answers into `docs/_discovery/12-open-questions.md` (add an "Answer: ..." line under each question) and commit. Questions you cannot answer yet stay as they are, and later files will keep the corresponding `[NEEDS CONFIRMATION]` label.

```text
You are working on a system that is RUNNING IN PRODUCTION. This step only READS and RECORDS: do not edit, format or refactor any code/config file; do not run migrations; do not run commands that write to the database or call external services. Allowed: reading files, listing directories, grep/ripgrep, reading git history (log, blame, show), building and running tests locally if they do not affect real data. If you are unsure whether a command is safe, ask me.

=== CONTEXT INPUT ===
[paste the content filled in under Input Context here]
=== END OF INPUT ===

Read the existing documents first: README*, docs/, the old CLAUDE.md, docs/_discovery/legacy-docs/ if present. Then scan the codebase within the scope given in the input. For a large repo, split by area (each independently deployed component or each large module) and hand each to a subagent to scan in parallel; a subagent returns a summary with file paths, not file contents. Do not read the whole repo sequentially in 1 context.

Write the results into the temporary directory `docs/_discovery/` (deleted in B7), one file per section using exactly the names below. Every finding carries the label [FROM CODE] (with path), [INFERRED] or [NEEDS CONFIRMATION]. Write as tables/bullets, one item per line, no prose.

- `01-repo-map.md` — directory tree at levels 2-3, one line per main directory stating its role; independently deployed components and entry points.
- `02-tech-stack.md` — languages, frameworks, versions (taken from project files/lock files, not guessed), main libraries by group (ORM, auth, logging, test, UI...). Note libraries that are out of support and version mismatches between components.
- `03-capabilities.md` — every behavior visible from the code: API endpoints (method + route + handler), frontend routes/screens, background jobs/cron, message queue consumers, webhooks, third-party integrations. One line each with the path. This is the raw material for FRs, so it must be complete, not sampled. Split into the headings `## Backend`, `## Frontend`, `## Jobs & integrations`.
- `04-data-model.md` — main entities/tables and relationships (from ORM models/migrations/schema). List separately tables that no code reads or writes any more (suspected dead).
- `05-vocabulary.md` — repeated class/entity/enum/table names, i18n keys, UI labels. Mark groups suspected to be the same concept under several names (e.g. `Student`, `Learner`, `Member`).
- `06-code-patterns.md` — layer/directory structure, error handling, validation, DB access, naming. Each pattern has prevalence figures and a list of exceptions (e.g. "18/22 controllers go through MediatR, 4 call DbContext directly: <file>"). Do not conclude "the convention is X" after seeing only 1-2 files.
- `07-tests.md` — frameworks, approximate counts per unit/integration/e2e layer, areas with and without tests, skipped tests. If tests can be run locally and safely, run them and record the result.
- `08-build-infra.md` — Dockerfiles, docker-compose, CI/CD pipelines, deploy scripts, IaC, environment variables read in code. Record only variable NAMES and never copy secret values; if a committed secret is found, record its location in `11-risks.md`.
- `09-decision-traces.md` — git log/blame on key files (project files, DI/startup, pipelines, the first migrations of large tables) to find major changes: library swaps, database changes, auth changes, module splits/merges. For each trace: commit hash, date, what changed, the reason if the commit/PR/comment states one, otherwise "reason unknown". Do not fill in reasons yourself.
- `10-anomalies.md` — old documents say A but the code does B; 2 places handle the same job in 2 ways; dead code; forgotten feature flags; important TODO/FIXME/HACK (summarized).
- `11-risks.md` — security (secrets in the repo, endpoints missing permission checks, string-concatenated SQL...), operations (no health check, irreversible migrations...), maintenance (hotspots: files changed often per git log with no tests). One line per risk with its location. This is a list for creating cards, not work to fix right away.
- `12-open-questions.md` — collect every [NEEDS CONFIRMATION], numbered Q-01, Q-02...; for each question note whom to ask (business or infrastructure) and which documentation files it affects.

When finished: tell me the number of open questions and the 3-5 points you are least confident about. Stop here; do not run on to the document-generation steps yourself.
```
