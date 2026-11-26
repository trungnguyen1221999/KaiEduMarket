---
date: 2026-11-26
status: Proposed
decided_on:
reconstructed: false
supersedes: []
superseded_by:
related: [FR-44, NFR-01, NFR-17]
cards: []
---
# PostgreSQL full-text search for Courses

## Context
Visitors and Students search Courses by keyword over title, description and content, and typing without diacritics must still match (FR-44). The database is PostgreSQL 18 (NFR-17).

## Options considered
- External search engine (Elasticsearch, Meilisearch): another service for a small catalog. Rejected.
- `LIKE` queries: slow and no ranking. Rejected.
- PostgreSQL full-text search with a search vector column, GIN index and the `unaccent` extension: selected.

## Decision
Course search uses PostgreSQL full-text search over the approved version, with `unaccent` and the `simple` configuration.

## Rationale
No extra component and fast enough for NFR-01.

## Trade-offs / consequences
No stemming for Vietnamese and only basic ranking.

## Evidence
docs/prd.md FR-44, NFR-17.
