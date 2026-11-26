---
date: 2026-11-26
status: Proposed
decided_on:
reconstructed: false
supersedes: []
superseded_by:
related: [NFR-03, NFR-11, NFR-17, NFR-23]
cards: []
---
# Tailwind CSS and shadcn/ui for both frontends

## Context
StudentWeb (Next.js 16) and AdminApp (React + Vite) are built by one developer and must look and behave consistently. No brand guideline or design system exists, and Student pages must reach LCP 2.5 s on mobile (NFR-03).

## Options considered
- A heavy component library (MUI, Ant Design): larger client bundles, harder to restyle, hurts NFR-03. Rejected.
- Hand-written CSS and components: slow for one developer and drifts between apps. Rejected.
- Tailwind CSS with shadcn/ui components (Radix primitives, copied into the repo), tokens as CSS variables in one shared package: selected.

## Decision
Both apps use Tailwind CSS and shadcn/ui, sharing design tokens and components from one monorepo package; video playback uses hls.js.

## Rationale
Small bundles for NFR-03, accessible primitives, and one token source for both apps; works in Next.js and in Vite.

## Trade-offs / consequences
A new shared package (`packages/ui`) that docs/architecture.md does not list yet. Components are owned by the project and must be maintained. Not yet confirmed by the product owner.

## Evidence
docs/prd.md NFR-03, NFR-17; docs/ux.md.
