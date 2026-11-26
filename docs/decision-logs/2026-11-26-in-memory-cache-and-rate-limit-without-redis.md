---
date: 2026-11-26
status: Proposed
decided_on:
reconstructed: false
supersedes: []
superseded_by:
related: [NFR-01, NFR-10, NFR-12]
cards: []
---
# In-memory cache and rate limiting without Redis

## Context
KaiEduMarket.md lists Redis in the development compose file, but no FR or NFR needs it. The system runs one API instance (NFR-12) and needs fast catalog reads (NFR-01) and rate limiting on checkout and payment (NFR-10).

## Options considered
- Redis for cache and rate limits: another service to run and secure, with no requirement behind it. Rejected for now.
- ASP.NET Core Output Cache and the built-in rate limiter in memory: selected.

## Decision
Use in-memory Output Cache for public catalog queries and the in-memory ASP.NET Core rate limiter; no Redis.

## Rationale
Meets NFR-01 and NFR-10 on a single instance with no extra component.

## Trade-offs / consequences
Cache and rate-limit counters are lost on restart and not shared across instances; scaling out requires adding Redis.

## Evidence
docs/KaiEduMarket.md (Task 0.10, Task 4.4); docs/prd.md NFR-12.
