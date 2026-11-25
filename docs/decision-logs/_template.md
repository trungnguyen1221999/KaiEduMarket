---
date: YYYY-MM-DD          # matches the file name prefix
status: Proposed          # Proposed | Active | Superseded | Deprecated
decided_on:               # only fill in if different from date
reconstructed: false      # true if reconstructed from code/history
supersedes: []            # file names of the decisions this one replaces
superseded_by:            # file name of the decision that replaces this one, if any
related: []               # e.g. [FR-03, NFR-01, Billing]
cards: []                 # e.g. [Kai-123]
---
# <Decision title>

## Context
<!-- What problem needed a decision, and why it had to be decided at that time. -->

## Options considered
<!-- One line per option, including rejected options and why they were rejected. -->

## Decision
<!-- One sentence: what was chosen. -->

## Rationale
<!-- Tie it to specific NFRs/constraints. For a reconstructed log with no evidence: "Unknown — needs confirmation from someone who knows the history". -->

## Trade-offs / consequences
<!-- What is lost, what risks it carries. -->

## Evidence
<!-- Commit hashes, PR links, file paths, old documents. Mandatory for reconstructed logs. -->