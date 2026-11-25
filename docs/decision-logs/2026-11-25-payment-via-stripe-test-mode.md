---
date: 2026-11-25
status: Active
decided_on:
reconstructed: false
supersedes: []
superseded_by:
related: [FR-10, FR-11, FR-12, FR-13, FR-53, NFR-07, NFR-22]
cards: []
---
# Payment through Stripe in test mode instead of VietQR

## Context
The reference PRD handles payment by showing a VietQR code and activating the order through a hook protected by `X-API-Token`. KaiEduMarket.md specifies Stripe (test mode) behind `IPaymentGateway`. The product owner decided which applies.

## Options considered
- VietQR + `X-API-Token` hook (reference PRD): rejected by the product owner for this project.
- Stripe Checkout Session (test mode) + signed webhook (KaiEduMarket.md Tasks 2.4, 2.5): selected.

## Decision
Payment uses Stripe Checkout in test mode; the signed Stripe webhook is the single source of truth for marking an order Paid.

## Rationale
Product owner instruction on 2026-11-25; matches KaiEduMarket.md. Protection moves from `X-API-Token` to `Stripe-Signature` verification and event-id deduplication (NFR-07).

## Trade-offs / consequences
Stripe retries non-2xx webhook responses, so the 400 returned on an amount/currency mismatch (FR-13) causes retries that are deduplicated by event id. Currency and order expiry are covered by their own logs. Live-mode payments are out of scope.

## Evidence
Product owner instruction in the PRD session, 2026-11-25; docs/KaiEduMarket.md (Tasks 2.4, 2.5).
