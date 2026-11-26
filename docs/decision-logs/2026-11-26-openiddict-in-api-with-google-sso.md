---
date: 2026-11-26
status: Active
decided_on:
reconstructed: false
supersedes: []
superseded_by:
related: [FR-03, FR-04, FR-05, NFR-06, NFR-08, NFR-09]
cards: []
---
# OpenIddict inside the API, with Google as external sign-in

## Context
Students and Instructors sign in with Google (FR-03, FR-04), Admin signs in with email and password, and both frontends need OAuth2/OIDC (NFR-06). An authorization server had to be chosen and placed.

## Options considered
- Hand-rolled JWT issuing: not standards-compliant and weak for refresh and revocation. Rejected.
- Separate authorization server service: more to deploy and operate for one developer. Rejected.
- OpenIddict hosted inside the API project with ASP.NET Core Identity as user store and Google as an external login provider: selected.

## Decision
OpenIddict runs inside the API; Authorization Code + PKCE for both frontends; ASP.NET Core Identity stores users; Google is an external provider.

## Rationale
Satisfies NFR-06 with the least operational complexity; role and ownership policies are enforced in the same process (NFR-08).

## Trade-offs / consequences
The API and the authorization server share one deployment and one failure domain.

## Evidence
docs/KaiEduMarket.md (Architecture decisions 2, Phase 3).
