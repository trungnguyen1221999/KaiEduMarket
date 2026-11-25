# A5: Generate `docs/deploy.md`

> Flow A · Run after: A4 · Model: `opus`/`opusplan` · Effort: `high`/`xhigh` · Fresh session

```text
Read the NFR table in `docs/prd.md` (uptime, security, compliance), and the Tech Stack and Security sections of `docs/architecture.md`. Write `docs/deploy.md`: an operations guide so the agent performs or assists deployment through the correct process. The file must satisfy the NFRs that were committed to, not just be technically correct (e.g. an uptime NFR of 99.9% requires matching health checks and rollback). If architecture.md does not state hosting/infra clearly, ask me before writing and do not choose yourself, because this is a real cost decision; once I decide, write a decision log.

Structure (keep the numbered headings exactly):
1. **Environments** — local/dev, staging, production: how they differ (config, database, domain), purpose.
2. **Infrastructure** — where each component is hosted (API, worker, frontend...), consistent with architecture.md.
3. **Environment variables/secrets** — where they are stored (never committed to the repo), how to obtain them when running locally, a table of required variable NAMES.
4. **Build & CI/CD** — the build steps; unit → integration → e2e tests are a mandatory gate, and the pipeline stops at the first layer that fails.
5. **Database migration** — how to run it in each environment; a migration must be reversible or have a rollback plan before it goes to production.
6. **Deploy procedure** — a numbered checklist with concrete commands: pre-check → build → migrate → deploy → smoke test.
7. **Rollback** — the conditions that require a rollback, and the steps for each environment.
8. **Post-deploy monitoring** — what to check right after deploy (error logs, health check endpoint, alerts).
9. **Rules for the agent** — exactly 1 line: "Deploy to production only when the user explicitly confirms in the current session (see CLAUDE.md section 8). Staging may be deployed automatically if the pipeline allows it."

Format: no more than ~200 lines. The agent reads this entire file on every deploy task, so prefer checklists and commands over generic explanation. Do not copy architecture.md content; point to the relevant section.
```
