---
date: 2026-11-26
status: Proposed
decided_on:
reconstructed: false
supersedes: []
superseded_by:
related: [FR-02, FR-16, FR-22, FR-49, NFR-01]
cards: []
---
# Keep the last approved version as a JSONB snapshot

## Context
A Published Course that is edited returns to Pending approval, yet visitors must not see unapproved changes and Students with an Enrollment keep watching the last approved version (FR-22, FR-49).

## Options considered
- Version rows for every Course, Lesson and Video table: heavy joins and migrations. Rejected.
- Hide edits behind a flag on the working copy: cannot show the old content while the new one is pending. Rejected.
- A `LastApprovedVersion` snapshot (JSONB, referencing immutable Video files by id) written on each approval, read by public and learning queries: selected.

## Decision
On every approval the Course is copied into a `LastApprovedVersion` JSONB snapshot; public and Enrollment-based reads use the snapshot, never the working copy.

## Rationale
One read per Course keeps list and detail fast (NFR-01) and separates editing from what people see.

## Trade-offs / consequences
Old Video files must be kept until the next approval, which costs storage. The snapshot duplicates Course data and must be written in the approval transaction.

## Evidence
docs/prd.md FR-22, FR-49; glossary term Last approved version.
