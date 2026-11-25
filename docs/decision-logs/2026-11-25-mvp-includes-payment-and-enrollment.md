---
date: 2026-11-25
status: Active
decided_on:
reconstructed: false
supersedes: []
superseded_by:
related: [FR-06, FR-07, FR-08, FR-10, FR-12, FR-14, FR-16, FR-23, FR-35, FR-36, FR-38, FR-43]
cards: []
---
# MVP includes cart, payment, enrollment and the full reference scope

## Context
The input's MVP scope said only "show and manage course, category based on KaiEduMarket.md". The product owner then said cart, coupon, orders, payment, enrollment and lesson access are all needed, and supplied a reference PRD (originally for the same project under another name) with the full MVP scope: course approval, search, video upload and streaming, revenue sharing and payout vouchers, Google SSO and email. The PRD had to fix the boundary.

## Options considered
- Catalog only: matches the literal input, but nothing would be sold. Rejected by the product owner.
- Catalog + cart, coupon, payment, enrollment, lesson access (without thumbnail upload and Instructor profile): an earlier draft; superseded by the reference scope.
- Full scope of the reference PRD, with Stripe instead of VietQR: selected.

## Decision
The MVP follows the scope of the reference PRD (FR-01 to FR-53, NFR-01 to NFR-23), keeping the name KaiEduMarket and paying through Stripe.

## Rationale
Stated by the product owner on 2026-11-25. KaiEduMarket.md defines the project as a commercial journey (browse, cart, payment, access).

## Trade-offs / consequences
A much larger MVP than the one-line input suggested. Several decisions in the reference (Mediator instead of MediatR, Next.js 16, PostgreSQL 18, Google SSO, Resend) differ from or extend KaiEduMarket.md; the PRD records the reference as the winner.

## Evidence
Product owner answers and reference PRD supplied in the PRD session, 2026-11-25; docs/KaiEduMarket.md (Project scope, Phases 1-2, 7).
