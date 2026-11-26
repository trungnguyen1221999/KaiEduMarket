---
date: 2026-11-26
status: Superseded
decided_on:
reconstructed: false
supersedes: []
superseded_by: 2026-11-26-host-everything-on-azure.md
related: [NFR-12, NFR-14, NFR-16, NFR-19]
cards: []
---
# Run on one VPS with Docker Compose and Nginx

## Context
The PRD gives no deadline, budget or team size (N/A), but sets 99% uptime (NFR-14), RPO 24 h / RTO 4 h (NFR-19) and 500 concurrent users on one API instance (NFR-12). Hosting is a real cost decision that the product owner has not confirmed.

## Options considered
- Managed PaaS or Kubernetes: more cost and operational surface than a small team without DevOps needs. Rejected for this scale.
- One VPS running API, StudentWeb, AdminApp, PostgreSQL and MinIO under Docker Compose, with Nginx as reverse proxy and video file server: selected.

## Decision
Deploy everything on one VPS with Docker Compose and Nginx; CI runs the tests before deploy.

## Rationale
Lowest cost and complexity that still meets NFR-14, NFR-16 and the single-instance assumption of NFR-12; Nginx also serves video files after the API authorizes (NFR-21, NFR-20).

## Trade-offs / consequences
No high availability: deploys and VPS failures cause downtime. RTO 4 h depends on a manual restore from backups kept outside the VPS (NFR-19). Detailed hosting steps belong to docs/deploy.md. Must be confirmed by the product owner before merge.

## Evidence
docs/prd.md NFR-12, NFR-14, NFR-16, NFR-19; docs/KaiEduMarket.md (Phase 9: Docker, Nginx, CI/CD).
