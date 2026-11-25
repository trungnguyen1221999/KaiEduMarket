# C1: Set up the `docs/decision-logs/` directory

> Shared by both flows. Run **first** (Flow A) or right after the context input (Flow B) · **No agent needed, costs no tokens.**
>
> The contents of `README.md` and `_template.md` are fixed, so copy them straight from [templates/decision-logs/](templates/decision-logs/) instead of having the model write them out again. This gives identical results in every project and costs no output tokens.
>
> Each decision is a separate file so that several branches can add decisions without conflicts, each decision has its own link for cards/PRs, and `git log` on a single file shows exactly the history of that decision.

Run at the root of the project repo (replace `<KIT>` with the path to the `docs/prompts` directory of this prompt kit):

```text
mkdir -p docs/decision-logs
cp <KIT>/templates/decision-logs/README.md    docs/decision-logs/README.md
cp <KIT>/templates/decision-logs/_template.md docs/decision-logs/_template.md
git add docs/decision-logs && git commit -m "docs: set up decision-logs"
```

If the repo already has `docs/decision-logs/README.md`, compare them by hand before overwriting.

This directory keeps being written to throughout the life of the project; `CLAUDE.md` (step C2) turns writing into it into a mandatory rule.