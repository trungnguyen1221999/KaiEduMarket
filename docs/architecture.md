# Architecture — KaiEduMarket

Sources: [prd.md](prd.md), [domain-glossary.md](domain-glossary.md). Team size, deadline and budget are N/A in the PRD, so the architecture **assumes a small team without dedicated DevOps and a single running instance** (NFR-12, NFR-14). Decision logs written here have `status: Proposed` until the product owner confirms them.

## 1. Architecture overview

The system is **one .NET modular monolith** (Clean Architecture in 4 projects: Domain, Application, Infrastructure, Api; CQRS: writes through EF Core + aggregates, reads through Dapper into DTOs, NFR-12) plus two frontends in one monorepo: `StudentWeb` (Next.js 16, SSR/ISR for SEO) and `AdminApp` (React SPA). Data lives in PostgreSQL 18; thumbnails and encrypted Videos live in private Azure Blob Storage containers. Everything runs on Azure: the API and `StudentWeb` in Azure Container Apps, `AdminApp` in Azure Static Web Apps, PostgreSQL on Azure Database for PostgreSQL Flexible Server. Modules are business folders inside each layer, call each other through Mediator or Application interfaces, and the write side never joins tables across modules. Why: [modular monolith](decision-logs/2026-11-26-clean-architecture-cqrs-modular-monolith.md), [Azure hosting](decision-logs/2026-11-26-host-everything-on-azure.md).

**Purchase flow:** the Student runs `Checkout` → `Order` (Pending) → `Payment` creates a `CheckoutSession` on Stripe → the Student pays on Stripe → `StripeWebhook` moves the Order to Paid with one conditional UPDATE, and in the **same transaction** writes an `OutboxMessage` and the `RevenueShare` (PendingShare). A background job reads the Outbox, creates the `Enrollment` and sends the Order paid email through Resend (NFR-02, NFR-05). `StudentWeb` polls the Order status (FR-11).

**Background work** (BackgroundService inside the API process, see the [outbox log](decision-logs/2026-11-26-outbox-and-hosted-services-for-background-work.md)): Outbox processing, scanning Expired/Cancelled Orders (FR-32, FR-52), the ffmpeg worker producing HLS for Videos (FR-35).

**Video flow:** the player asks the API for access (checks Enrollment, `PreviewLesson` or ownership) → the API returns an HLS playlist whose segment URLs are short-lived signed Blob URLs, and serves the AES key only after the same check; the segments are encrypted, so a leaked URL is useless without the key ([log](decision-logs/2026-11-26-storage-and-protected-video-streaming.md)).

```mermaid
flowchart LR
  G[Visitor / Student] -->|HTTPS| NX[Azure ingress: www / admin / api]
  A[Admin / Instructor] -->|HTTPS| NX
  NX --> SW[StudentWeb Next.js<br/>server-side session]
  NX --> AA[AdminApp React SPA]
  NX -->|/api/v1, /connect| API[Api .NET<br/>OpenIddict + Modules + BackgroundService]
  SW -->|API client, token in session| API
  AA -->|OIDC Code + PKCE| API
  ST[Stripe] -->|StripeWebhook + Stripe-Signature| NX
  API -->|Checkout Session| ST
  API -->|EF Core writes, Dapper reads| PG[(PostgreSQL 18)]
  API -->|signed URL| BL[(Azure Blob Storage: thumbnails + videos)]
  AA -.->|PUT thumbnail| BL
  API -->|ffmpeg HLS| BL
  G -.->|signed segment URLs| BL
  API -->|email| RS[Resend]
  API -->|sign-in| GG[Google OIDC]
  API -->|structured logs| AI[Application Insights]
```

## 2. Tech Stack

| Component | Choice | Reason (tied to NFR) | Decision log |
|---|---|---|---|
| Architecture style | Modular monolith, Clean Architecture + CQRS (EF Core writes / Dapper reads) | NFR-01, NFR-12, NFR-16 | [log](decision-logs/2026-11-26-clean-architecture-cqrs-modular-monolith.md) |
| Backend | .NET 10, ASP.NET Core Minimal API, OpenAPI, `/api/v1` | NFR-17, NFR-13 | none (input constraint) |
| Mediator | Mediator (martinothamar, MIT) | NFR-17 | none (PRD NFR-17) |
| Request validation | FluentValidation in the Mediator pipeline, structured 400 per field | FR-26 | none |
| Database | PostgreSQL 18 (full-text search + `unaccent`) | NFR-17, NFR-01, FR-44 | [full-text search](decision-logs/2026-11-26-postgresql-full-text-search-for-courses.md) |
| Authn | OpenIddict + ASP.NET Core Identity inside the API; Google external login | NFR-06 | [log](decision-logs/2026-11-26-openiddict-in-api-with-google-sso.md) |
| StudentWeb | Next.js 16 App Router, SSR/ISR, server-side session | NFR-11, NFR-03, NFR-06 | none (PRD NFR-17) |
| AdminApp | React (Vite) SPA with `react-oidc-context` | NFR-06, NFR-17 | [monorepo log](decision-logs/2026-11-26-turborepo-monorepo-with-generated-api-client.md) |
| API client | pnpm + Turborepo monorepo, `@hey-api/openapi-ts` | NFR-13 | same log |
| Payments | Stripe Checkout (test mode) behind `IPaymentGateway`, EUR | NFR-07, NFR-04 | [Stripe](decision-logs/2026-11-25-payment-via-stripe-test-mode.md), [EUR](decision-logs/2026-11-25-single-currency-eur.md) |
| Background jobs | BackgroundService + `OutboxMessage` table | NFR-02, NFR-05 | [log](decision-logs/2026-11-26-outbox-and-hosted-services-for-background-work.md) |
| Paid exactly once | Conditional UPDATE + unique Stripe event id + unique Enrollment | NFR-04 | [log](decision-logs/2026-11-26-prevent-double-paid-with-conditional-update.md) |
| Video | ffmpeg → HLS AES-128 in a private Blob container; the API checks access, serves the playlist with short-lived signed segment URLs and serves the AES key | NFR-21, NFR-20 | [log](decision-logs/2026-11-26-storage-and-protected-video-streaming.md) |
| Last approved version | `LastApprovedVersion` JSONB snapshot | NFR-01, FR-22 | [log](decision-logs/2026-11-26-last-approved-version-as-jsonb-snapshot.md) |
| Thumbnails | Azure Blob Storage, signed (SAS) upload URL | FR-23 | same log as video |
| Cache / rate limit | In-memory Output Cache + RateLimiter, no Redis | NFR-01, NFR-10, NFR-12 | [log](decision-logs/2026-11-26-in-memory-cache-and-rate-limit-without-redis.md) |
| Email | Resend | NFR-18 | none (PRD NFR-18) |
| Logs and health | Serilog to Application Insights, CorrelationId (`X-Correlation-Id`, in logs, ProblemDetails and responses); `/health/live`, `/health/ready` (PostgreSQL, Blob Storage) | NFR-15, NFR-14 | [log](decision-logs/2026-11-26-host-everything-on-azure.md) |
| Tests | xUnit with its built-in `Assert`, integration tests on real PostgreSQL (Testcontainers), Playwright for end-to-end | NFR-16, NFR-04 | none |
| Hosting | Azure for everything: Container Apps (API, StudentWeb), Static Web Apps (AdminApp), PostgreSQL Flexible Server, Blob Storage, Key Vault, Container Registry, Azure Monitor; GitHub Actions deploys; see deploy.md | NFR-14, NFR-19, NFR-16 | [log](decision-logs/2026-11-26-host-everything-on-azure.md) |

## 3. Modules

Module names follow the Code column of the glossary; `Identity` and `Notification` are **internal technical names**.

### Module: Course
- Responsibility: `Course`, `Lesson`, `Category`, `PreviewLesson`, lifecycle `Draft` → `PendingApproval` → `Published`/`Rejected`, `CourseApproval`, `LastApprovedVersion`, public list, search and detail.
- FRs: FR-01, 02, 17, 19–23, 36, 44, 45, 49, 51. Depends on: `Instructor`, `Video`.
- Terms: `RejectionReason`, `Resubmit`. Public queries read `LastApprovedVersion` (only when `Published`); editing a `Published` Course returns it to `PendingApproval` (Admin edits need no approval).

### Module: Instructor
- Responsibility: `InstructorApproval` (assigns the role and creates `InstructorProfile` in one transaction; existing tokens are revoked so the new role takes effect), editing own profile, setting or clearing `InstructorShareRate`.
- FRs: FR-18, 39, 40, 43. Depends on: `Identity`, `Revenue` (reads `DefaultShareRate`).

### Module: Video
- Responsibility: accepts mp4 uploads up to 1 GB, ffmpeg worker → HLS AES-128, `VideoProcessingStatus`, signed playlist and key serving, `VideoErrorReport`.
- FRs: FR-16, 34, 35, 46, 50. NFR-20, 21. Depends on: `Enrollment` (access check), `Course`.

### Module: Cart
- Responsibility: one `Cart` per `Student`; add or remove a Course; rejects a Course that already has an `Enrollment`.
- FRs: FR-06, 29, 30. Depends on: `Coupon`, `Enrollment` (read), `Course` (read price).

### Module: Coupon
- Responsibility: Admin creates and manages `Coupon`; computes `FinalPrice` by percentage, expiry and Course restriction.
- FRs: FR-07, 31. Depends on: `Course` (read).

### Module: Order
- Responsibility: `Checkout` (idempotency key) → `Order` with `OrderItem` lines (price at Checkout, ratio copied when `Paid`); state machine `Pending`/`OnHold`/`Paid`/`Expired`/`Cancelled`; `OrderResolution`; expiry and auto-cancel job; `OrderHistory`.
- FRs: FR-08, 09, 24, 32, 33, 37, 52. Depends on: `Cart`, `Coupon`, `Enrollment`, `Revenue`. Checkout rejects a Course already enrolled or in a still-valid `Pending`/`OnHold` Order.

### Module: Payment
- Responsibility: creates the `CheckoutSession` (order reference in metadata, idempotency key), `StripeWebhook`, `Payment` (one row per webhook outcome), `AmountDiscrepancy`.
- FRs: FR-10–13, 53. NFR-04, 07, 10. Depends on: `Order`.
- Webhook: verify `Stripe-Signature` on the raw body, then outcome by Order state. Full amount and currency, Order `Pending` and unexpired or `OnHold` → `Paid`, 200. Already `Paid` or repeated event id → 200, no change. `Expired`/`Cancelled`, or `Pending` past its expiry → `OnHold`, 200 (FR-53). Amount or currency mismatch → `OnHold`, 400 (FR-13).
- `errorCode`: `INVALID_SIGNATURE`, `ORDER_NOT_FOUND`, `AMOUNT_MISMATCH`, `INVALID_REQUEST` (400); `INTERNAL_ERROR` (500).

### Module: Enrollment
- Responsibility: creates `Enrollment` from the Outbox (idempotent, unique Student + Course), revokes it on `Cancelled`, `MyCourses`, the Order paid email trigger.
- FRs: FR-14, 15, 33 (revoke), 16 (decides learning access). Depends on: `Order`, `Notification`.

### Module: Revenue
- Responsibility: `RevenueShare` (`PendingShare` → approved), `Balance`, `Payout` never above `Balance`, `Revenue` dashboard queries, `DefaultShareRate` from configuration.
- FRs: FR-25, 38, 39, 47, 48. Depends on: `Instructor` (reads `InstructorShareRate`), `Order`.

### Module: Identity
- Responsibility: OpenIddict + ASP.NET Core Identity (`/connect/authorize`, `/connect/token`, PKCE required), roles `Student`/`Instructor`/`Admin` (an Instructor also keeps the Student role; `Guest` means not signed in), role policies, `ICurrentUser` and `OwnershipGuard` for ownership checks, Google sign-in (first sign-in creates the Student and marks the id_token `first_sign_in=true` for FR-27; failures return `access_denied` to the client), Admin email + password page, seeding the `Admin`, password change (Admin only), sign-out at `/connect/logout` revoking all of the user's tokens, OIDC clients `admin-app` and `student-web` registered from configuration.
- FRs: FR-03, 04, 05, 41, 42. Depends on: `Notification` (Welcome email, FR-27).

### Module: Notification
- Responsibility: shared Outbox infrastructure (`OutboxMessage`, a handler per message type that must be idempotent, a processor with `Enabled`, `PollingInterval`, `BatchSize` settings) and email through `IEmailSender` implemented with Resend; kept apart from Enrollment so an email failure never blocks learning access.
- FRs: FR-14 (email), FR-27. NFR-18. Depends on: none.

## 4. Security

**Authn (NFR-06):** Authorization Code + PKCE. `AdminApp` is a public client (`react-oidc-context`), keeps tokens in SPA memory, takes the role from the id_token only to choose menus, signs out via `/connect/logout`. `StudentWeb` is a confidential OIDC client on the server with an encrypted httpOnly cookie session, no localStorage; a server-side proxy refreshes the session with the refresh token and sends Visitors from protected pages (Cart, My courses, Order history, payment) to sign-in and back. Sign-out revokes tokens (FR-04), and the API checks token validity in the database so a revoked token is rejected immediately. `StripeWebhook` is outside OIDC and accepts only a valid `Stripe-Signature` (NFR-07).

**Authz (FR-05, NFR-08):** role policies on endpoints plus ownership checks in handlers (IDOR defense). Matrix:

| Action | Guest | Student | Instructor | Admin |
|---|---|---|---|---|
| View list, detail, `PreviewLesson` | ✔ | ✔ | ✔ | ✔ |
| Cart, Checkout, `MyCourses`, `OrderHistory` | — | own | own (also a Student) | — |
| Watch Video (non-preview) | — | with `Enrollment` | own Course | ✔ |
| Send `VideoErrorReport` | — | with `Enrollment` | — | receives |
| Create/edit Course, Lesson, upload Video, mark `PreviewLesson` | — | — | own Course | any Course |
| Submit for approval, `Resubmit`, edit `InstructorProfile` | — | — | own | — |
| `CourseApproval`, Category, Coupon, `InstructorApproval`, `OrderResolution`, Order list, ratios, approve `PendingShare`, `Payout` | — | — | — | ✔ |
| `Revenue` dashboard, `Balance` | — | — | own | all |

**Secrets (NFR-22):** the seed Admin password is random, written to `secret.json` (in `.gitignore`) once when the API starts, and stored hashed by Identity (PBKDF2). The Stripe API keys, webhook signing secret, Google client secret, Resend key and playback-token signing key live in Azure Key Vault and reach the apps as secrets; storage access uses a managed identity with no key.

**Default threats:**
- Injection: Dapper uses parameters only, no string-built SQL; search uses `websearch_to_tsquery` with a parameter.
- IDOR and mass assignment: handlers check ownership (Order, Cart, Course, Lesson); input DTOs list fields explicitly.
- Upload (FR-35): extension, mp4 magic bytes and the 1 GB limit checked in the API; GUID file names; ffmpeg called with an argument list (no shell) and a timeout. Thumbnails: signed (SAS) PUT limited by type and size.
- XSS and CSRF: React escapes by default and any course HTML must be sanitized on the server; the API uses Bearer tokens and the StudentWeb cookie is `SameSite=Lax`.
- Rate limit (NFR-10): checkout and payment group at 10 requests per minute per user, then 429 with `errorCode: RATE_LIMITED`.
- NFR-09: HTTPS enforced by Azure ingress with managed certificates, CORS only for the `AdminApp` and `StudentWeb` origins, security headers. Errors use ProblemDetails with no stack trace (FR-26).
- Logs never contain tokens or passwords; `Payout` and `OrderResolution` record who acted.

## 5. Performance

| Target | How it is met |
|---|---|
| NFR-01 list/detail p95 ≤ 300 ms at 100 rps | One Dapper SQL per query (no N+1), indexes on `(Status, CategoryId)`, price and `PublishedAt`; a GIN-indexed search vector (internal technical name) on the approved version; Output Cache 30–60 s cleared on approval |
| NFR-03 LCP ≤ 2.5 s, NFR-11 | SSR/ISR with revalidate, `next/image`, thumbnails served from Blob Storage with cache headers, per-Course metadata |
| NFR-02 Paid → Enrollment ≤ 30 s p95 | Outbox polled about every 2 s, `FOR UPDATE SKIP LOCKED`, batch processing |
| NFR-04/05 | Conditional UPDATE + unique keys; Paid and `OutboxMessage` in one transaction |
| NFR-20 video ≤ 3 s p95 | Short HLS segments (2–4 s), playback token checked without a database call, segments fetched directly from Blob Storage |
| NFR-12 | One API replica (min 1, max 1 until Redis exists); PostgreSQL connection pool; limited parallel ffmpeg processes so they do not starve the API |
| Order expiry job (FR-32, FR-52) | Scan every 30 s on an index `(Status, ExpiresAt)` |

## 6. Data model overview

```mermaid
erDiagram
  User ||--o| InstructorProfile : "is Instructor"
  InstructorProfile ||--o{ Course : owns
  Category ||--o{ Course : classifies
  Course ||--o{ Lesson : contains
  Course ||--o{ LastApprovedVersion : snapshots
  Lesson ||--o| Video : has
  Video ||--o{ VideoErrorReport : reported_in
  User ||--o| Cart : has
  Cart ||--o{ CartItem : lists
  User ||--o{ Order : places
  Order ||--|{ OrderItem : contains
  Coupon ||--o{ Order : applied_to
  Order ||--o{ Payment : receives
  Order ||--o{ OutboxMessage : emits
  User ||--o{ Enrollment : learns
  Course ||--o{ Enrollment : grants
  OrderItem ||--o| RevenueShare : yields
  InstructorProfile ||--o{ RevenueShare : earns
  InstructorProfile ||--o{ Payout : paid_by
```

Internal technical names (not in the glossary): `User` (Identity account; roles are Identity roles), `CartItem`, `OutboxMessage`, `ProcessedStripeEvent` (unique Stripe event id), the idempotency key of `Checkout`, the search vector column. `Balance` has no table: approved `RevenueShare` minus `Payout`. `InstructorShareRate` lives on `InstructorProfile` and `DefaultShareRate` in configuration. Each `Payment` records one webhook outcome, including mismatches.

## 7. Technical risks

**Trade-offs and scale:**
- Cache and rate limits in memory are lost on restart and not shared; scaling out needs Redis ([log](decision-logs/2026-11-26-in-memory-cache-and-rate-limit-without-redis.md)).
- ffmpeg jobs and the Outbox share the API process: heavy videos compete with requests for CPU; split a worker out when measured.
- OpenIddict in the same process: an API outage also stops sign-in.
- A playback token can be shared until it expires; AES-128 is not DRM.
- Full-text search uses the `simple` configuration + `unaccent`: no Vietnamese stemming, basic ranking.
- `LastApprovedVersion`: old Video files stay until the next approval and cost storage.

**FRs/NFRs not met or uncertain:**
- **FR-32 (PRD gap):** an Order expires with its Stripe session, but FR-10 starts payment as a separate step. A Pending Order with no session never expires and FR-52 never starts. The PRD must say when such an Order expires.
- **FR-10 (PRD gap):** a Course with price 0 cannot go through a Stripe Checkout Session; the PRD is silent on free Courses.
- **Stripe limits:** the 30-minute minimum session lifetime and the minimum amount in EUR must be verified with Stripe before building.
- **FR-13:** returning 400 makes Stripe retry for days; retries are deduplicated by event id, so only noise remains.
- **NFR-14:** one API replica on Azure Container Apps: new revisions overlap during a deploy, but a replica or region failure still means downtime; 99% depends on the Azure SLA of each service (to verify).
- **NFR-19:** RTO 4 h relies on Azure PostgreSQL point-in-time restore and Blob soft delete and versioning; the restore is not rehearsed yet. Belongs to the deploy document.
- **NFR-12 + NFR-20:** 500 concurrent viewers depend on Blob Storage throughput; no measurement exists and the architecture makes no commitment; Azure Front Door is the later option.
- **NFR-17:** PostgreSQL 18 must be available on Azure Database for PostgreSQL Flexible Server; verify before provisioning.
- **FR-41, NFR-22:** a `secret.json` file does not persist in a Container Apps replica; the seed Admin password needs another secret location (proposed: Key Vault). Needs an owner decision.
- **FR-35:** a 1 GB source plus the HLS output must fit the replica's temporary storage; size it or mount a file share.
- **NFR-18:** the Resend free-plan quota (to verify) may not cover 10,000 accounts; remaining emails wait in the Outbox and arrive late.
- **NFR-23:** a 1 GB upload in a single request has no resume; weak networks may fail. Option: resumable upload (for example tus).
- **FR-33 (PRD gap):** cancelling a `Paid` Order revokes the `Enrollment`, but there is no rule for the `RevenueShare` already created (cancel the `PendingShare`? negative `Balance`?). Needs an owner decision.
- **NFR-17:** Mediator (martinothamar) replaces the MediatR named in KaiEduMarket.md, and .NET 10, PostgreSQL 18, Next.js 16 are recent; verify versions at setup.
- **NFR-11, NFR-16:** the Lighthouse ≥ 90 and 70% coverage thresholds can only be verified by measurement and CI; the architecture enables but does not guarantee them.
