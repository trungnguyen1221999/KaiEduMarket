# Flow B principles (read before running)

Flow B is used when the product is already running in production and needs maintenance and further development with Claude Code, but has no documentation set or the old documents have drifted far from the code. This flow reads the current source code to rebuild a documentation set with the same structure as Flow A, so both flows share one CLAUDE.md and one way of working.

1. **Code can answer "what" and "how", but not "why" or "what it should have been".** If the code has a bug, the agent will read that bug as a feature. So all reconstructed content must carry a source label:
   - `[FROM CODE]`: seen directly in code/config, with the file path.
   - `[INFERRED]`: deduced from several signs, no direct evidence yet.
   - `[NEEDS CONFIRMATION]`: not enough data or the code contradicts itself; someone who knows the system must answer.

   If the reconstructed documentation set has no `[NEEDS CONFIRMATION]` label at all, the agent is almost certainly making things up.
2. **Keep the current state (as-is) and the desired state (to-be) separate.** Do not write "the code does this" and "it should do this" in the same paragraph.
3. **Read only, do not change code.** Even when an obvious defect is found, it only goes on a list to create Kanban cards.
4. **Do not invent historical reasons.** A reconstructed decision log records a reason only when there is evidence (commit, PR, comment, old document). Without evidence, write "Unknown".
5. **Old documents are input, not overwritten.** When an old document contradicts the code: the code is the current state, the old document is the "old intent". Record both and tag `[NEEDS CONFIRMATION]`.
6. **Do not cram a large repo into one context.** B0 uses subagents to scan areas in parallel and then writes the results to `docs/_discovery/`, one file per section. Later prompts read only the section files they need and open specific code files only when verification is needed.
7. **Review first, then it becomes law.** Do the whole flow on a separate branch (e.g. `docs/bootstrap`) and merge only after someone who knows the system has reviewed it.
