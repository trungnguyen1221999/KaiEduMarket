# Input Context (Flow B, fill in before running B0)

> This is input you fill in yourself, not a prompt. When it is filled in, paste it into the marked place in [B0](b0-codebase-scan.md).

```text
## Context of the project in operation (fill in by hand)
- Product name:
- Who the product serves and what job it does for them (a few sentences):
- Repo scope to document (the whole repo, or only directories X, Y; which directories to skip: vendor, generated code, copied-in libraries...):
- Independently deployed components (API, worker, web, mobile, admin...):
- Where existing documents are (README, wiki, ADR, design files...). Documents outside the repo should be exported and placed in docs/_discovery/legacy-docs/:
- Known legacy/sensitive areas that are "do not touch unless required", and why:
- Problems encountered in maintenance (recurring bugs, hard-to-change parts, parts that often break on deploy...):
- Real infrastructure that the code does not show (hosting, where secrets are stored, reverse proxy, cron on the server, external services...):
- Kanban tool and card code format:
- Who knows the system's history (to know whom to ask when you hit [NEEDS CONFIRMATION]):
```
