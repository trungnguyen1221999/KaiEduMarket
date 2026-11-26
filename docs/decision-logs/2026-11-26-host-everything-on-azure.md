---
date: 2026-11-26
status: Proposed
decided_on:
reconstructed: false
supersedes: [2026-11-26-run-on-one-vps-with-docker-compose-and-nginx.md]
superseded_by:
related: [NFR-12, NFR-14, NFR-15, NFR-16, NFR-19, NFR-21, NFR-22]
cards: []
---
# Host everything on Azure

## Context
architecture.md proposed one VPS with Docker Compose and Nginx. The product owner asked to put everything in the cloud and, for all services, to prefer Azure. The domain is `kaiedumarket.com`, staging must have its own cloud resources, and VPS provider and size were left undecided.

## Options considered
- One VPS (Docker Compose + Nginx): the earlier proposal; superseded by the product owner's request.
- Mixed vendors (Vercel for StudentWeb, Neon for PostgreSQL): the product owner first suggested them, then preferred a single provider for all services. Not chosen.
- Azure for all services: Container Apps for the API and StudentWeb (Docker images, revisions with rollback, jobs), Static Web Apps for AdminApp, Database for PostgreSQL Flexible Server, Blob Storage, Key Vault, Container Registry and Azure Monitor: selected. Container Apps over App Service was chosen by the agent and is not yet confirmed.

## Decision
Everything runs on Azure, with production and staging as separate resource groups and GitHub Actions deploying both.

## Rationale
One provider keeps identity, networking, secrets and monitoring together for a small team (NFR-16); managed PostgreSQL backups and Blob versioning serve RPO and RTO (NFR-19); Application Insights serves logging and uptime checks (NFR-14, NFR-15).

## Trade-offs / consequences
Monthly cost is higher than one VPS and SKU sizes and region are undecided. Nginx and MinIO are no longer used; video delivery changes to signed Blob URLs (see the video storage log). PostgreSQL 18 availability on Azure must be verified (NFR-17). The API stays at one replica because cache and rate limits are in memory.

## Evidence
Product owner answers in the deploy session, 2026-11-26; docs/architecture.md section 2.
