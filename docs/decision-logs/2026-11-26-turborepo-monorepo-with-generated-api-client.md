---
date: 2026-11-26
status: Active
decided_on:
reconstructed: false
supersedes: []
superseded_by:
related: [NFR-11, NFR-13, NFR-17]
cards: []
---
# Turborepo monorepo with a generated API client

## Context
Two frontends (Next.js student web, React management app) call the same API and must stay in sync with it (NFR-13).

## Options considered
- Two separate repositories with hand-written clients: types drift and breaking API changes surface late. Rejected.
- One monorepo where an OpenAPI-generated client package is shared by both apps: selected.

## Decision
A Turborepo + pnpm monorepo with `apps/web`, `apps/admin` and a `packages/api-client` generated from the API's OpenAPI schema.

## Rationale
A changed DTO produces compile errors in both apps at once (NFR-13); Next.js 16 and React stay independent per NFR-17.

## Trade-offs / consequences
Client regeneration must be run whenever the API schema changes.

## Evidence
docs/KaiEduMarket.md (Architecture decisions 3, Phase 5).
