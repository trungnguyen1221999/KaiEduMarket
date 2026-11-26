---
date: 2026-11-26
status: Active
decided_on:
reconstructed: false
supersedes: []
superseded_by:
related: [NFR-01, NFR-12, NFR-16, FR-26]
cards: []
---
# Clean Architecture with CQRS as a modular monolith

## Context
The backend must serve public catalog reads fast (NFR-01), scale to 500 concurrent users on one API instance (NFR-12) and keep business logic unit-testable (NFR-16). Team size is one person with AI assistance, so operational complexity must stay low.

## Options considered
- Layered N-tier (controllers + services): fastest to start, but business rules leak and are hard to test without a database. Rejected.
- Microservices per bounded context: operational cost too high for one developer. Rejected.
- Clean Architecture + DDD + CQRS in one deployable API, with bounded contexts as folders: selected.

## Decision
One ASP.NET Core API in four projects (Domain, Application, Infrastructure, Api); writes use EF Core and aggregates, reads use Dapper projections straight into DTOs.

## Rationale
Matches the architecture decisions in docs/KaiEduMarket.md. Keeps invariants in Domain (NFR-16) and lets read queries be tuned independently (NFR-01, NFR-12).

## Trade-offs / consequences
More ceremony per feature (command, handler, validator). Two data-access styles to maintain. A single deployable unit means background work shares the API process (see the outbox decision).

## Evidence
docs/KaiEduMarket.md (Architecture decisions 1, Solution structure).
