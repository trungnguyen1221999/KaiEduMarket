# B5: Reconstruct `docs/deploy.md`

> Flow B · Run after: B4 · Model: `opus` · Effort: `xhigh` · Fresh session

```text
Read `docs/_discovery/08-build-infra.md`, `11-risks.md`, `12-open-questions.md` (answers about infrastructure); the NFR table in `docs/prd.md`; the Overview, Tech Stack and Security sections in `docs/architecture.md`. Directly read the CI/CD pipelines, Dockerfiles, docker-compose, deploy scripts, IaC and per-environment config files. Write `docs/deploy.md` describing the deploy process CURRENTLY IN USE, detailed enough for the agent to follow that exact process. Infrastructure not shown in the repo (servers, where secrets are stored, reverse proxy, cron on the server...) comes from the context input and the answers in 12-open-questions.md; if missing, [NEEDS CONFIRMATION], do not guess production infrastructure.

Structure (keep the 10 numbered headings exactly):
1. **Environments** — the environments that really exist, how they differ, purpose.
2. **Infrastructure** — where each component is hosted.
3. **Environment variables/secrets** — where they are stored, how to obtain them when running locally, a table of required variable NAMES. Do not copy secret values into any file; if secrets are in the repo, record the location in section 10.
4. **Build & CI/CD** — describe exactly the test gates that exist. If the pipeline currently does NOT block deploy when tests fail, say exactly that.
5. **Database migration** — how it is really done (runs automatically at app startup, run by hand, scripts...). Rule for every new change: backward-compatible with the running code (expand → migrate → contract), because old instances may run in parallel during deploy.
6. **Deploy procedure** — a numbered checklist with concrete commands, exactly as currently done.
7. **Rollback** — the real procedure if there is one; if there never was one, write "none yet" with a minimal proposal [PROPOSED - NEEDS REVIEW].
8. **Post-deploy monitoring** — what really exists to confirm the system is healthy.
9. **Rules for the agent** — exactly 1 line: "Every production deploy and every command that affects production data/infrastructure needs explicit confirmation in the current session (see CLAUDE.md section 8)."
10. **Operational gaps** — missing health check, missing rollback, error-prone manual steps, secrets in the repo... each line with its location and severity.

Format: no more than ~200 lines. The agent reads the whole file on every deploy task, so prefer checklists and commands over generic explanation. Do not copy architecture.md content.
```
