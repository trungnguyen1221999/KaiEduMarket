---
date: 2026-11-26
status: Proposed
decided_on:
reconstructed: false
supersedes: []
superseded_by:
related: [FR-12, FR-53, NFR-04, NFR-07]
cards: []
---
# Prevent a double Paid with a conditional update and unique keys

## Context
Stripe can deliver the same event repeatedly or concurrently, and the polling page and an Admin can touch the same Order. An Order must become Paid exactly once and an Enrollment must never be duplicated (NFR-04).

## Options considered
- Check status in code, then save: loses races between two requests. Rejected.
- Distributed lock: extra infrastructure for one instance. Rejected.
- Single conditional UPDATE (status in Pending or On hold, matching Order reference, amount and currency) plus a unique Stripe event id and a unique Student+Course Enrollment: selected.

## Decision
The webhook marks an Order Paid with one atomic conditional UPDATE and relies on unique constraints for the Stripe event id and for Enrollment.

## Rationale
The database decides the winner, so concurrency on one or many instances cannot produce two Paid transitions (NFR-04); fits the transaction that also writes the `OutboxMessage` (NFR-05).

## Trade-offs / consequences
Losing requests see zero rows updated and must return 200 without changing data. Needs race-condition tests.

## Evidence
docs/KaiEduMarket.md (Tasks 2.5, 2.9, 8.4).
