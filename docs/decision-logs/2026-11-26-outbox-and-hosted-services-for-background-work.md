---
date: 2026-11-26
status: Active
decided_on:
reconstructed: false
supersedes: []
superseded_by:
related: [FR-14, FR-32, FR-35, FR-38, FR-52, NFR-02, NFR-04, NFR-05]
cards: []
---
# Outbox pattern with Hosted Services for background work

## Context
When an Order becomes Paid, the Enrollment, Revenue share and Order paid email must follow without ever being lost or duplicated (NFR-04, NFR-05), within 30 seconds (NFR-02). Order expiry (FR-32, FR-52) and video encoding (FR-35) also need background execution.

## Options considered
- Do all follow-up work inside the webhook request: a crash or slow email loses work and delays Stripe's response. Rejected.
- External message broker: extra infrastructure for one developer. Rejected.
- Outbox table written in the same transaction as the state change, processed by ASP.NET Core Hosted Services: selected.

## Decision
State changes write an `OutboxMessage` in the same transaction; Hosted Services in the API process poll it and run idempotent handlers; the same mechanism hosts the expiry and video encoding jobs.

## Rationale
Gives NFR-05 directly and keeps NFR-02 achievable with a short polling interval.

## Trade-offs / consequences
At-least-once delivery, so every handler must be idempotent. Jobs share CPU with the API on a single instance (risk recorded in docs/architecture.md).

## Evidence
docs/KaiEduMarket.md (Architecture decisions 4 and 5, Tasks 2.6, 2.7).
