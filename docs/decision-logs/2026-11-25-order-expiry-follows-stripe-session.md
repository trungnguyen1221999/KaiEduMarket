---
date: 2026-11-25
status: Active
decided_on:
reconstructed: false
supersedes: []
superseded_by:
related: [FR-32, FR-52, FR-53]
cards: []
---
# Order expiry follows the Stripe session expiry

## Context
The reference PRD expires an unpaid order after 15 minutes. A Stripe Checkout Session cannot expire that fast (its minimum lifetime is to be verified with Stripe), so a student could still pay after the order was Expired.

## Options considered
- Keep the 15-minute order expiry and let the Stripe session live longer: leaves a window where payment succeeds for an Expired order, handled only by FR-53.
- Order expires when its Stripe Checkout Session expires: selected.

## Decision
An Order becomes Expired when its Stripe Checkout Session expires, replacing the fixed 15-minute limit.

## Rationale
Product owner instruction on 2026-11-25 ("let the expires time for stripe"); keeps the order state aligned with what Stripe will still accept.

## Trade-offs / consequences
Unpaid orders stay Pending for 30 minutes, the Stripe Checkout Session lifetime chosen by the product owner (Stripe's minimum, to verify). FR-53 still covers late events.

## Evidence
Product owner answer in the PRD session, 2026-11-25.
