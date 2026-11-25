---
date: 2026-11-25
status: Active
decided_on:
reconstructed: false
supersedes: []
superseded_by:
related: [FR-10, FR-12, FR-13]
cards: []
---
# Single currency: EUR

## Context
Stripe requires a currency on every payment, and the order amount and currency are checked against the webhook (FR-12, FR-13). Multi-currency is out of scope, so one currency had to be chosen.

## Options considered
- EUR (€): selected by the product owner.
- Other currencies: not chosen.

## Decision
All prices, orders and Stripe payments use EUR (€).

## Rationale
Product owner instruction on 2026-11-25.

## Trade-offs / consequences
No other currency can be sold; supporting one later is a new decision and a schema/API change.

## Evidence
Product owner answer in the PRD session, 2026-11-25.
