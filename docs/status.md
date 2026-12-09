# Status — KaiEduMarket

Backlog and progress of the MVP. Sources: [prd.md](prd.md), [architecture.md](architecture.md), [ux.md](ux.md), [deploy.md](deploy.md), [conventions.md](conventions.md). Card code format: `KAI-<number>`. Checkbox legend: `[ ]` not done, `[~]` Review, `[x]` Done.

**Update convention:** when a card changes status, edit its checkbox in section 1 and its acceptance-criteria checkboxes in section 2 in the same commit. New cards take the next number and are never inserted in between.

**Open decisions that block specific cards (PRD gaps, see [architecture.md](architecture.md) section 7):** free Courses with price 0 (KAI-34); a Pending Order that never got a Stripe session (KAI-41); the `RevenueShare` of an Order cancelled after Paid (KAI-42, KAI-47); Azure region, SKU sizes and budget (KAI-9 to KAI-11, KAI-76); seed Admin password location (KAI-15).

## 1. Phases

Cards inside a phase can run in parallel unless a dependency says otherwise. Phases overlap where dependencies allow (for example phase 7 starts when its backend cards are done).

### Phase 0: Foundations
- [~] KAI-1 Monorepo bootstrap: pnpm + Turborepo workspace and .NET solution with Clean Architecture (Domain, Application, Infrastructure, Api), gitignore and secrets excluded · Epic: Platform · Depends: none
- [ ] KAI-2 Platform module: pipeline, errors, health, versioning · Epic: Platform · Depends: KAI-1
- [ ] KAI-3 Persistence foundation and local environment · Epic: Platform · Depends: KAI-1
- [ ] KAI-4 Frontend monorepo and UI package · Epic: Frontend foundation · Depends: none
- [ ] KAI-5 Test infrastructure · Epic: Quality · Depends: KAI-1, KAI-3
- [ ] KAI-6 Outbox infrastructure · Epic: Platform · Depends: KAI-3
- [ ] KAI-7 CI pipeline with unit and integration gates · Epic: CI/CD · Depends: KAI-1, KAI-4, KAI-5
- [ ] KAI-8 Generated API client · Epic: Frontend foundation · Depends: KAI-2, KAI-4

### Phase 1: Staging infrastructure and first deploy
- [ ] KAI-9 Azure staging core resources · Epic: Infrastructure · Depends: none
- [ ] KAI-10 Azure staging data resources · Epic: Infrastructure · Depends: KAI-9
- [ ] KAI-11 Azure staging compute and domains · Epic: Infrastructure · Depends: KAI-9, KAI-10
- [ ] KAI-12 Dockerfiles and image build · Epic: CI/CD · Depends: KAI-1, KAI-4
- [ ] KAI-13 Staging deploy pipeline · Epic: CI/CD · Depends: KAI-2, KAI-3, KAI-7, KAI-11, KAI-12

### Phase 2: Identity
- [ ] KAI-14 Identity server and role policies · Epic: Identity · Depends: KAI-2, KAI-3
- [ ] KAI-15 Seed Admin, Sign in with email, Change password, Sign out · Epic: Identity · Depends: KAI-14
- [ ] KAI-16 Sign in with Google · Epic: Identity · Depends: KAI-14
- [ ] KAI-17 Welcome email · Epic: Notification · Depends: KAI-6, KAI-16

### Phase 3: Catalog backend
- [ ] KAI-18 Category management · Epic: Catalog · Depends: KAI-14
- [ ] KAI-19 Course create and edit · Epic: Catalog · Depends: KAI-14, KAI-18
- [ ] KAI-20 Lesson and Preview lesson management · Epic: Catalog · Depends: KAI-19
- [ ] KAI-21 Thumbnail upload and file storage adapter · Epic: Catalog · Depends: KAI-19
- [ ] KAI-22 Submit for approval and Course approval · Epic: Catalog · Depends: KAI-19, KAI-20
- [ ] KAI-23 Reject Course and Resubmit · Epic: Catalog · Depends: KAI-22
- [ ] KAI-24 Last approved version · Epic: Catalog · Depends: KAI-22, KAI-23
- [ ] KAI-25 Instructor approval · Epic: Instructor · Depends: KAI-14
- [ ] KAI-26 Instructor profile edit and delete · Epic: Instructor · Depends: KAI-25
- [ ] KAI-27 Course list query · Epic: Catalog · Depends: KAI-24
- [ ] KAI-28 Course detail query · Epic: Catalog · Depends: KAI-24
- [ ] KAI-29 Course search · Epic: Catalog · Depends: KAI-24

### Phase 4: Enrollment, Ordering and Payment
- [ ] KAI-30 Enrollment and My courses query · Epic: Enrollment · Depends: KAI-19
- [ ] KAI-31 Cart · Epic: Ordering · Depends: KAI-19, KAI-30
- [ ] KAI-32 Coupon management · Epic: Ordering · Depends: KAI-14
- [ ] KAI-33 Apply Coupon to the Cart · Epic: Ordering · Depends: KAI-31, KAI-32
- [ ] KAI-34 Checkout and Order · Epic: Ordering · Depends: KAI-33
- [ ] KAI-35 Order history and Order list queries · Epic: Ordering · Depends: KAI-34
- [ ] KAI-36 Stripe Checkout Session and payment status · Epic: Payment · Depends: KAI-34
- [ ] KAI-37 Stripe webhook marks the Order Paid · Epic: Payment · Depends: KAI-6, KAI-36
- [ ] KAI-38 Webhook On hold cases · Epic: Payment · Depends: KAI-37
- [ ] KAI-39 Enrollment created when an Order is Paid · Epic: Enrollment · Depends: KAI-6, KAI-30, KAI-37
- [ ] KAI-40 Order paid email · Epic: Notification · Depends: KAI-17, KAI-39
- [ ] KAI-41 Order expiry and auto-cancel jobs · Epic: Ordering · Depends: KAI-34, KAI-36
- [ ] KAI-42 Order resolution by an Admin · Epic: Ordering · Depends: KAI-37, KAI-38, KAI-39

### Phase 5: Video and learning backend
- [ ] KAI-43 Video upload and Processing status · Epic: Video · Depends: KAI-20, KAI-21
- [ ] KAI-44 ffmpeg HLS encryption worker · Epic: Video · Depends: KAI-6, KAI-43
- [ ] KAI-45 Video access and playback · Epic: Video · Depends: KAI-20, KAI-30, KAI-44
- [ ] KAI-46 Video error report · Epic: Video · Depends: KAI-30, KAI-44

### Phase 6: Revenue backend
- [ ] KAI-47 Revenue share and ratios · Epic: Revenue · Depends: KAI-6, KAI-25, KAI-37
- [ ] KAI-48 Approve Pending share and Balance · Epic: Revenue · Depends: KAI-47
- [ ] KAI-49 Payout voucher · Epic: Revenue · Depends: KAI-48
- [ ] KAI-50 Revenue dashboard queries · Epic: Revenue · Depends: KAI-47

### Phase 7: Student web UI
- [ ] KAI-51 StudentWeb shell and server-side session · Epic: Student web · Depends: KAI-4, KAI-8, KAI-16
- [ ] KAI-52 Course list screen · Epic: Student web · Depends: KAI-27, KAI-29, KAI-51
- [ ] KAI-53 Course detail screen · Epic: Student web · Depends: KAI-28, KAI-51
- [ ] KAI-54 Cart screen · Epic: Student web · Depends: KAI-31, KAI-33, KAI-51
- [ ] KAI-55 Checkout and Payment result screens · Epic: Student web · Depends: KAI-36, KAI-38, KAI-54
- [ ] KAI-56 My courses screen · Epic: Student web · Depends: KAI-30, KAI-51
- [ ] KAI-57 Learning page · Epic: Student web · Depends: KAI-45, KAI-46, KAI-51
- [ ] KAI-58 Order history screen · Epic: Student web · Depends: KAI-35, KAI-51

### Phase 8: Management app UI
- [ ] KAI-59 AdminApp shell, sign-in and Account menu · Epic: Management app · Depends: KAI-4, KAI-8, KAI-15, KAI-16
- [ ] KAI-60 Courses list and Course editor · Epic: Management app · Depends: KAI-19, KAI-21, KAI-59
- [ ] KAI-61 Lessons and Video upload screens · Epic: Management app · Depends: KAI-20, KAI-43, KAI-60
- [ ] KAI-62 Submit for approval, Resubmit and re-approval warning · Epic: Management app · Depends: KAI-22, KAI-23, KAI-24, KAI-60
- [ ] KAI-63 Course approval screen · Epic: Management app · Depends: KAI-22, KAI-23, KAI-59
- [ ] KAI-64 Category and Coupon screens · Epic: Management app · Depends: KAI-18, KAI-32, KAI-59
- [ ] KAI-65 Instructor approval and Instructor profile screens · Epic: Management app · Depends: KAI-25, KAI-26, KAI-47, KAI-59
- [ ] KAI-66 Order list and Order resolution screens · Epic: Management app · Depends: KAI-35, KAI-42, KAI-59
- [ ] KAI-67 Revenue dashboard screen · Epic: Management app · Depends: KAI-50, KAI-59
- [ ] KAI-68 Pending share and Payout voucher screens · Epic: Management app · Depends: KAI-48, KAI-49, KAI-59
- [ ] KAI-69 Video error report screen · Epic: Management app · Depends: KAI-46, KAI-59

### Phase 9: Quality and hardening
- [ ] KAI-70 End-to-end suite (gate 3) · Epic: Quality · Depends: KAI-13, KAI-53, KAI-55, KAI-57, KAI-62, KAI-63
- [ ] KAI-71 Concurrency and idempotency tests · Epic: Quality · Depends: KAI-37, KAI-38, KAI-39
- [ ] KAI-72 Security verification · Epic: Quality · Depends: KAI-14, KAI-34, KAI-43, KAI-45
- [ ] KAI-73 Performance verification · Epic: Quality · Depends: KAI-13, KAI-27, KAI-28, KAI-39, KAI-45
- [ ] KAI-74 Web vitals and SEO audit · Epic: Quality · Depends: KAI-13, KAI-52, KAI-53
- [ ] KAI-75 Instructor usability trial · Epic: Quality · Depends: KAI-60, KAI-61, KAI-62

### Phase 10: Production release
- [ ] KAI-76 Azure production infrastructure · Epic: Infrastructure · Depends: KAI-13
- [ ] KAI-77 Production deploy pipeline and rollback rehearsal · Epic: CI/CD · Depends: KAI-70, KAI-71, KAI-72, KAI-76
- [ ] KAI-78 Monitoring alerts and availability test · Epic: Operations · Depends: KAI-76
- [ ] KAI-79 Backups and restore drill · Epic: Operations · Depends: KAI-10, KAI-76
- [ ] KAI-80 Go-live checklist · Epic: Operations · Depends: KAI-73, KAI-74, KAI-75, KAI-77, KAI-78, KAI-79

## 2. Card details

Every card also meets the Definition of Done and [review-checklist.md](review-checklist.md).

### Phase 0

**KAI-1 Monorepo bootstrap: pnpm + Turborepo workspace and .NET solution skeleton** · FR/NFR: NFR-17
Initialize the repository as a single monorepo: a pnpm workspace managed by Turborepo for the frontend packages, and a `.NET` solution for the backend, following Clean Architecture with four backend projects (`Domain`, `Application`, `Infrastructure`, `Api`) plus the two test projects, per the rules of [conventions.md](conventions.md) section 3.
- [x] `pnpm-workspace.yaml` and root `turbo.json` are added; frontend packages are empty placeholders for now
- [x] `KaiEduMarket.sln` contains the four Clean Architecture projects (`Domain`, `Application`, `Infrastructure`, `Api`) with references pointing inward only (`Api` → `Infrastructure`/`Application` → `Domain`), plus the two test projects
- [x] `Directory.Build.props`, `BannedSymbols.txt` and `.editorconfig` are in place and `dotnet format --verify-no-changes` passes
- [x] Module folders exist as in conventions section 2
- [x] Root `.gitignore` excludes build artifacts, `node_modules`, `secrets.json` and `.env`/`.env.*` files; no secret or env file is tracked in git
- [x] On a clean machine, `pnpm install` and `dotnet build` both complete successfully
- [x] `pnpm turbo build` runs successfully across the (currently empty) frontend packages

**KAI-2 Platform module: pipeline, errors, health, versioning** · FR/NFR: FR-26, NFR-09, NFR-13, NFR-15
Mediator with a validation behavior, one exception middleware, correlation id, health endpoints, URL versioning, OpenAPI, CORS and security headers.
- [ ] Invalid input returns a 400 ProblemDetails with `errors` per field and `correlationId`
- [ ] An unexpected error returns 500 with no stack trace; every error body has `errorCode`
- [ ] `/health/live` and `/health/ready` (PostgreSQL) answer; all routes are under `/api/v1`; `openapi.json` is served
- [ ] CORS allows only configured origins and security headers are present on responses

**KAI-3 Persistence foundation and local environment** · FR/NFR: NFR-12, NFR-17
`AppDbContext` with snake_case naming, migrations workflow, Dapper connection factory and `docker compose` with PostgreSQL 18 and Azurite.
- [ ] `docker compose up -d` starts PostgreSQL 18 and Azurite; `dotnet ef database update` applies an empty initial migration
- [ ] A sample Dapper query and an EF Core write both run against the local database
- [ ] Enums are stored as text with the glossary Code names

**KAI-4 Frontend monorepo and UI package** · FR/NFR: NFR-17
Turborepo + pnpm with `apps/web` (Next.js 16), `apps/admin` (React + Vite), `packages/ui` (Tailwind, shadcn/ui, tokens from [ux.md](ux.md) section 4).
- [ ] `pnpm install`, `pnpm build`, `pnpm lint`, `pnpm typecheck` and `pnpm format:check` pass
- [ ] Both apps render a page that uses a `packages/ui` component and the tokens
- [ ] ESLint rules of conventions section 3 are active

**KAI-5 Test infrastructure** · FR/NFR: NFR-16
Test projects with xUnit `Assert`, NSubstitute, Testcontainers PostgreSQL, `WebApplicationFactory`, builders and a fake `TimeProvider`.
- [ ] A sample unit test and a sample integration test (real PostgreSQL) pass
- [ ] A command computes line coverage for Domain and Application and fails below 70%

**KAI-6 Outbox infrastructure** · FR/NFR: NFR-02, NFR-05
`OutboxMessage`, repository written in the caller's transaction, processor with `Enabled`, `PollingInterval`, `BatchSize`, idempotent handler contract.
- [ ] A message written in a transaction is processed by its handler; a rolled-back transaction leaves no message
- [ ] A failing handler leaves the message for retry; two processors never take the same message (`FOR UPDATE SKIP LOCKED`)

**KAI-7 CI pipeline with unit and integration gates** · FR/NFR: NFR-16
`.github/workflows/ci.yml` with build, lint, unit tests, integration tests, coverage gate.
- [ ] A pull request runs build, format and lint, then unit tests, then integration tests in that order and stops at the first failure
- [ ] Coverage below 70% for Domain and Application fails the run

**KAI-8 Generated API client** · FR/NFR: NFR-13
`packages/api-client` generated from `openapi.json` with `@hey-api/openapi-ts`.
- [ ] `pnpm generate:client` regenerates the client; changing a DTO field causes compile errors in both apps
- [ ] The client is never edited by hand (lint rule blocks deep imports)

### Phase 1

**KAI-9 Azure staging core resources** · FR/NFR: NFR-14, NFR-22
Resource group, Container Registry, Key Vault, Log Analytics and Application Insights, DNS zone for `kaiedumarket.com`. Needs the region decision.
- [ ] Resources exist with the names of [deploy.md](deploy.md) section 2 and are reachable by `az`
- [ ] No secret value is stored outside Key Vault

**KAI-10 Azure staging data resources** · FR/NFR: NFR-17, NFR-19
PostgreSQL Flexible Server (verify version 18 is available) and the Blob storage account with `thumbnails` and `videos` containers.
- [ ] PostgreSQL accepts a connection from the migrate job; backup retention is 14 days
- [ ] Blob soft delete (14 days) and versioning are on; containers are private

**KAI-11 Azure staging compute and domains** · FR/NFR: NFR-14
Container Apps environment and apps, migrate job, Static Web App, custom domains with managed certificates.
- [ ] `https://api.staging.kaiedumarket.com`, `https://www.staging.kaiedumarket.com` and `https://admin.staging.kaiedumarket.com` answer over HTTPS
- [ ] API app runs min 1, max 1 replica with probes on the health endpoints

**KAI-12 Dockerfiles and image build** · FR/NFR: NFR-16
Multi-stage Dockerfiles for the API and the Next.js standalone StudentWeb, built and pushed by CI.
- [ ] Both images build in CI and are pushed to the registry tagged with the git SHA

**KAI-13 Staging deploy pipeline** · FR/NFR: NFR-14, NFR-16
`deploy.yml` deploying to staging on merge to `main` with OIDC login, migrate job, revision traffic shift and smoke test ([deploy.md](deploy.md) section 6).
- [ ] A merge to `main` deploys the health-endpoint-only API and the web apps to staging and the smoke steps pass
- [ ] A failed gate stops the deploy

### Phase 2

**KAI-14 Identity server and role policies** · FR/NFR: FR-05, NFR-06, NFR-08
ASP.NET Core Identity, OpenIddict (Authorization Code + PKCE), clients `admin-app` and `student-web`, policies for Admin, Instructor, Student, `ICurrentUser`, `OwnershipGuard`.
- [ ] A client obtains tokens through the authorization code flow with PKCE; a request without PKCE is refused
- [ ] A call outside the caller's role returns 403; an anonymous call to a protected route returns 401

**KAI-15 Seed Admin, Sign in with email, Change password, Sign out** · FR/NFR: FR-04, FR-41, FR-42, NFR-22
Seeding of the first Admin with a random password, the email and password sign-in page, password change, sign-out revoking tokens. Needs the decision on where the seed password is written.
- [ ] First start creates one Admin with `trungnguyen1221999@gmail.com` and a random password stored outside source control
- [ ] An Admin signs in with email and password, changes the password and the next sign-in uses the new one
- [ ] Signing out revokes the tokens and a revoked token is rejected at once

**KAI-16 Sign in with Google** · FR/NFR: FR-03
Google external login for Students and Instructors.
- [ ] First Google sign-in creates a Student and marks the id token `first_sign_in=true`
- [ ] A cancelled or failed sign-in returns `access_denied` to the client

**KAI-17 Welcome email** · FR/NFR: FR-27, NFR-18
`IEmailSender` with a Resend implementation and the Welcome email sent from the Outbox.
- [ ] A first Google sign-in creates one `OutboxMessage` in the same transaction and one email is sent; a repeat sends none
- [ ] The email confirms the account and links to `/courses`; no separate verification step

### Phase 3

**KAI-18 Category management** · FR/NFR: FR-17
- [ ] An Admin creates, renames and deletes a Category; an empty name is rejected with a field error
- [ ] An Instructor or Student calling these endpoints gets 403

**KAI-19 Course create and edit** · FR/NFR: FR-19, FR-22
Create and edit a Course (information, price in EUR, Category) as `Unpublished`; lists for the Management app.
- [ ] An Instructor creates a Course owned by them; it is `Unpublished`
- [ ] An Instructor editing another Instructor's Course gets 403; an Admin can edit any Course
- [ ] The Course list shows own Courses to an Instructor and all Courses to an Admin, with status

**KAI-20 Lesson and Preview lesson management** · FR/NFR: FR-20, FR-45
- [ ] Lessons are added, edited, deleted and reordered through the Course aggregate only
- [ ] An Instructor owning the Course or an Admin marks a Lesson as Preview lesson; others get 403

**KAI-21 Thumbnail upload and file storage adapter** · FR/NFR: FR-23
`IFileStorage` on Azure Blob (Azurite locally) and signed upload URLs limited by type and size.
- [ ] The API returns a signed upload URL; an uploaded image is attached to the Course
- [ ] A wrong type or too large file is refused

**KAI-22 Submit for approval and Course approval** · FR/NFR: FR-21, FR-36
- [ ] Submit for approval on a Course with no Lesson is rejected with a reason; with at least one Lesson it becomes `PendingApproval`
- [ ] An Admin approves it and it becomes `Published`; an Instructor trying to approve gets 403; an Admin publishing needs no approval

**KAI-23 Reject Course and Resubmit** · FR/NFR: FR-49, FR-51
- [ ] An Admin rejects a Course with a required Rejection reason; it becomes `Rejected` and is hidden from Visitors
- [ ] The Instructor reads the reason and Resubmit returns the Course to `PendingApproval`

**KAI-24 Last approved version** · FR/NFR: FR-22, FR-49, NFR-01
`LastApprovedVersion` JSONB snapshot written on approval.
- [ ] Editing a `Published` Course by its Instructor makes it `PendingApproval` while public reads still show the last approved version
- [ ] An Admin edit needs no approval; a Student with an Enrollment keeps the last approved version while re-approval or rejection is pending

**KAI-25 Instructor approval** · FR/NFR: FR-40
- [ ] An Admin approves a registered Student as Instructor; the role is assigned and an `InstructorProfile` is created in one transaction
- [ ] The user's existing tokens are revoked so the new role applies at the next sign-in

**KAI-26 Instructor profile edit and delete** · FR/NFR: FR-18, FR-43
- [ ] An Instructor edits only their own profile; another Instructor gets 403
- [ ] An Admin edits or deletes a profile and the change shows on the related Courses

**KAI-27 Course list query** · FR/NFR: FR-01, NFR-01
- [ ] Anonymous callers get only `Published` Courses, paginated, filterable by Category, sortable by price or date
- [ ] One SQL statement per request; Output Cache on the list; a load check shows p95 within 300 ms locally at 100 rps

**KAI-28 Course detail query** · FR/NFR: FR-02, NFR-01
- [ ] The detail returns information, price, ordered Lesson titles with Preview markers, Instructor and Category, from the last approved version
- [ ] A Course that is not `Published` or does not exist returns 404

**KAI-29 Course search** · FR/NFR: FR-44
- [ ] A keyword searches title, description and content of the approved version with PostgreSQL full-text search; typing without diacritics matches names with diacritics
- [ ] Only `Published` Courses are returned, paginated

### Phase 4

**KAI-30 Enrollment and My courses query** · FR/NFR: FR-15, NFR-04
- [ ] `Enrollment` is unique per Student and Course (database constraint)
- [ ] My courses returns exactly the Student's enrolled Courses

**KAI-31 Cart** · FR/NFR: FR-06, FR-29, FR-30
- [ ] A signed-in Student adds and removes Courses in their own Cart and sees the total
- [ ] A Course the Student already has an Enrollment for is rejected with 409

**KAI-32 Coupon management** · FR/NFR: FR-31
- [ ] An Admin creates and manages Coupons (percentage, expiry, Course restriction); other roles get 403

**KAI-33 Apply Coupon to the Cart** · FR/NFR: FR-07
- [ ] A valid Coupon recalculates the Final price; an expired or inapplicable one returns a clear error and leaves the Cart unchanged

**KAI-34 Checkout and Order** · FR/NFR: FR-08, FR-09, NFR-10
Free Courses (price 0) are not defined in the PRD; do not implement them until decided.
- [ ] Checkout turns the Cart into one `Pending` Order with `OrderItem` lines and prices at that moment
- [ ] The same idempotency key sent twice creates exactly one Order
- [ ] More than 10 checkout or payment requests per minute per user return 429 `RATE_LIMITED`

**KAI-35 Order history and Order list queries** · FR/NFR: FR-24, FR-37
- [ ] A Student sees only their own Orders with statuses; an Admin sees all Orders including `OnHold`

**KAI-36 Stripe Checkout Session and payment status** · FR/NFR: FR-10, FR-11
`IPaymentGateway` with a Stripe adapter (test mode, EUR, order reference in metadata, idempotency key, 30-minute session; verify the minimum lifetime with Stripe).
- [ ] Starting payment on a `Pending` Order returns the Stripe-hosted page URL
- [ ] The payment status endpoint returns the current Order status; a fake gateway is used in tests

**KAI-37 Stripe webhook marks the Order Paid** · FR/NFR: FR-12, NFR-04, NFR-05, NFR-07
- [ ] A missing or invalid `Stripe-Signature` returns 400 `INVALID_SIGNATURE` and changes nothing
- [ ] A valid event with matching reference, amount and currency sets the Order `Paid` once with one conditional UPDATE and writes an `OutboxMessage` in the same transaction
- [ ] The same Stripe event id delivered twice, or concurrently, still gives one Paid transition

**KAI-38 Webhook On hold cases** · FR/NFR: FR-13, FR-53
- [ ] An amount or currency mismatch moves the Order to `OnHold`, records the `AmountDiscrepancy` and returns 400 `AMOUNT_MISMATCH`
- [ ] A payment for an `Expired` or `Cancelled` Order is recorded, the Order becomes `OnHold`, no Enrollment is created and the webhook returns 200

**KAI-39 Enrollment created when an Order is Paid** · FR/NFR: FR-14, NFR-02, NFR-04, NFR-05
- [ ] The Outbox handler creates one Enrollment per Course in the Order within 30 s at p95; handling the message twice creates no duplicate

**KAI-40 Order paid email** · FR/NFR: FR-14, NFR-18
- [ ] One email via Resend is sent per Paid Order with order code, Courses, total and a link to `/my-courses`; an email failure does not block the Enrollment

**KAI-41 Order expiry and auto-cancel jobs** · FR/NFR: FR-32, FR-52
A `Pending` Order with no Stripe session has no expiry rule in the PRD; ask before covering it.
- [ ] A `Pending` Order whose Stripe Checkout Session expired becomes `Expired`
- [ ] An `Expired` Order not handled by an Admin after 1 hour becomes `Cancelled`

**KAI-42 Order resolution by an Admin** · FR/NFR: FR-33
Cancelling an Order that was already Paid has an open Revenue share question (see the blocking decisions).
- [ ] An Admin sets an Order in any status to `Paid` (creates the Enrollment) or `Cancelled`
- [ ] Cancelled on an Order that has an Enrollment revokes it

### Phase 5

**KAI-43 Video upload and Processing status** · FR/NFR: FR-35
- [ ] Only mp4 files up to 1 GB are accepted (content type and magic bytes checked); others are rejected
- [ ] The Lesson shows `Processing` after upload

**KAI-44 ffmpeg HLS encryption worker** · FR/NFR: FR-35, NFR-21
- [ ] A Hosted Service encodes an uploaded Video to HLS AES-128 in the private `videos` container with a timeout and an argument list (no shell)
- [ ] The status becomes `Ready`, or `Error` with a message when ffmpeg fails

**KAI-45 Video access and playback** · FR/NFR: FR-16, FR-34, FR-46, NFR-08, NFR-20, NFR-21
- [ ] A Student with an Enrollment, the owning Instructor and an Admin get a playlist with short-lived signed segment URLs and the AES key
- [ ] A Visitor or Student without an Enrollment gets 401 or 403 and no content, except for a Preview lesson
- [ ] A Student with an Enrollment can still watch while the Course is hidden or in re-approval

**KAI-46 Video error report** · FR/NFR: FR-50
- [ ] A Student with an Enrollment sends a Video error report for a Lesson in `Error`; an Admin lists them with the related Lesson

### Phase 6

**KAI-47 Revenue share and ratios** · FR/NFR: FR-38, FR-39
- [ ] When an Order becomes Paid, one `RevenueShare` per Instructor and Course is recorded as `PendingShare`, using the Custom ratio or the General ratio, copied into the Order
- [ ] An Admin sets or clears a Custom ratio; it affects only Orders that become Paid afterwards

**KAI-48 Approve Pending share and Balance** · FR/NFR: FR-47
- [ ] An Admin approves a Pending share and it is added to the Instructor's Balance (approved shares minus Payout vouchers)

**KAI-49 Payout voucher** · FR/NFR: FR-48
- [ ] An Admin creates a Payout voucher (Instructor, amount, time, creator); an amount above the Balance is rejected in the same transaction that would write it

**KAI-50 Revenue dashboard queries** · FR/NFR: FR-25
- [ ] An Admin gets Revenue per Instructor and date range; an Instructor gets only their own with Revenue share and Balance

### Phase 7

**KAI-51 StudentWeb shell and server-side session** · FR/NFR: FR-03, FR-04, NFR-06
Layout and header ([ux.md](ux.md) section 2), skeleton, toast and `parseProblem()`, confidential OIDC client with an encrypted httpOnly cookie session.
- [ ] Sign in with Google returns to the page being viewed; Sign out ends the session; no token is in `localStorage`
- [ ] A Visitor opening a page that needs sign-in is sent to Sign in with Google and returned

**KAI-52 Course list screen** · FR/NFR: FR-01, FR-44, NFR-03, NFR-11
- [ ] `/courses` shows the card grid with Category filter, sorting and search, with loading, empty and error states of the Browse flow
- [ ] Server-rendered with per-page metadata

**KAI-53 Course detail screen** · FR/NFR: FR-02, FR-30, FR-46, NFR-11
- [ ] `/courses/[slug]` shows price, Instructor, Lessons with Preview badge and a Preview lesson plays in place
- [ ] The button is Add to cart, Start learning (already enrolled) or Sign in with Google (Visitor)

**KAI-54 Cart screen** · FR/NFR: FR-06, FR-07, FR-29, FR-30
- [ ] Remove a Course, apply and remove a Coupon, see the Final price; states and messages follow the Cart flow of ux.md

**KAI-55 Checkout and Payment result screens** · FR/NFR: FR-08, FR-09, FR-10, FR-11, FR-13, FR-32, FR-53
- [ ] Checkout sends the Student to Stripe; Payment result polls the status and shows Paid, Expired and On hold as the Checkout flow of ux.md describes
- [ ] Pressing Checkout twice yields one Order

**KAI-56 My courses screen** · FR/NFR: FR-15
- [ ] `/my-courses` lists exactly the enrolled Courses and has the empty state

**KAI-57 Learning page** · FR/NFR: FR-16, FR-34, FR-50, NFR-20
- [ ] The Video plays with hls.js, shows Processing and Error states and the Send error report button; no Enrollment redirects to Course detail

**KAI-58 Order history screen** · FR/NFR: FR-37
- [ ] `/orders` shows own Orders with status badges: table from `md` up, cards below

### Phase 8

**KAI-59 AdminApp shell, sign-in and Account menu** · FR/NFR: FR-04, FR-42, NFR-06
- [ ] `/sign-in` offers Sign in with Google (Instructor) and Sign in with email (Admin); the sidebar shows items by role
- [ ] The Account menu has Sign out and, for an Admin, Change password; below 640 px the app shows the desktop-only message

**KAI-60 Courses list and Course editor** · FR/NFR: FR-19, FR-22, FR-23
- [ ] Create and edit a Course with price, Category and thumbnail; the table shows status badges; editing another Instructor's Course is not offered

**KAI-61 Lessons and Video upload screens** · FR/NFR: FR-20, FR-35, FR-45
- [ ] Add, edit, delete and reorder Lessons, set the Preview badge, upload a Video with progress and see Processing, Ready or Error
- [ ] A wrong type or size is reported when the file is chosen

**KAI-62 Submit for approval, Resubmit and re-approval warning** · FR/NFR: FR-21, FR-22, FR-51
- [ ] A checklist blocks Submit for approval without a Lesson; a Rejected Course shows the Rejection reason banner and Resubmit
- [ ] Editing a Published Course first shows the confirmation modal about hiding until approval

**KAI-63 Course approval screen** · FR/NFR: FR-36, FR-49
- [ ] An Admin approves, or rejects with a required Rejection reason in a modal; the row leaves the queue

**KAI-64 Category and Coupon screens** · FR/NFR: FR-17, FR-31
- [ ] Admin CRUD tables and forms with field errors for Category and Coupon

**KAI-65 Instructor approval and Instructor profile screens** · FR/NFR: FR-18, FR-39, FR-40, FR-43
- [ ] An Admin approves a user as Instructor through a confirmation modal, edits or deletes a profile and sets or clears a Custom ratio
- [ ] An Instructor edits only their own profile

**KAI-66 Order list and Order resolution screens** · FR/NFR: FR-24, FR-33
- [ ] The Order list filters by status with On hold and Expired first; the Order resolution modal states the effect before Paid or Cancelled

**KAI-67 Revenue dashboard screen** · FR/NFR: FR-25
- [ ] An Admin sees Revenue per Instructor and date range; an Instructor sees only their own with Revenue share and Balance

**KAI-68 Pending share and Payout voucher screens** · FR/NFR: FR-47, FR-48
- [ ] An Admin approves Pending shares and creates a Payout voucher with the modal and the "higher than the Balance" error

**KAI-69 Video error report screen** · FR/NFR: FR-50
- [ ] An Admin lists Video error reports with the related Lesson

### Phase 9

**KAI-70 End-to-end suite (gate 3)** · FR/NFR: NFR-16
Playwright against staging.
- [ ] Scenarios pass: buy a Course with the Stripe test card, sign in, publish a Course through approval, learn a Lesson
- [ ] Production deploy is blocked unless this suite passes for the same SHA

**KAI-71 Concurrency and idempotency tests** · FR/NFR: NFR-04, NFR-05
- [ ] Repeated and concurrent webhook deliveries give one Paid transition and one Enrollment; a crash between Paid and the Outbox handler loses no Enrollment

**KAI-72 Security verification** · FR/NFR: NFR-08, NFR-09, NFR-10, NFR-21, NFR-22
- [ ] Integration tests show 401 and 403 for each protected endpoint group and no Video access without Enrollment
- [ ] Security headers, CORS origins and the rate limit are verified; CI has a secret scan that finds no committed secret

**KAI-73 Performance verification** · FR/NFR: NFR-01, NFR-02, NFR-12, NFR-20
- [ ] On staging: catalog list and detail p95 ≤ 300 ms at 100 rps, 500 concurrent users on one API replica, Paid to Enrollment ≤ 30 s at p95, Video start ≤ 3 s at p95
- [ ] Results are written down; a miss becomes a new card

**KAI-74 Web vitals and SEO audit** · FR/NFR: NFR-03, NFR-11
- [ ] `/courses` and `/courses/[slug]` reach LCP ≤ 2.5 s (p75, mobile) and Lighthouse SEO ≥ 90

**KAI-75 Instructor usability trial** · FR/NFR: NFR-23
- [ ] At least 3 real Instructors each complete update profile, create a Course and Lessons, upload a Video and Submit for approval on the first attempt without direct support

### Phase 10

**KAI-76 Azure production infrastructure** · FR/NFR: NFR-14
- [ ] The staging resources of KAI-9 to KAI-11 exist in the production resource group with the production domains and Key Vault

**KAI-77 Production deploy pipeline and rollback rehearsal** · FR/NFR: NFR-14, NFR-16
- [ ] `workflow_dispatch` with the `production` environment needs a reviewer approval and runs the steps of deploy.md section 6
- [ ] A rollback to the previous revision is rehearsed on staging following section 7

**KAI-78 Monitoring alerts and availability test** · FR/NFR: NFR-02, NFR-14, NFR-15
- [ ] The availability test, error, latency, restart, database and Outbox alerts of deploy.md section 8 exist and notify the product owner
- [ ] A request can be traced by CorrelationId in Application Insights

**KAI-79 Backups and restore drill** · FR/NFR: NFR-19
- [ ] A restore of PostgreSQL to a point in time is rehearsed in staging within the 4-hour RTO and the time is recorded; Blob restore is verified

**KAI-80 Go-live checklist** · FR/NFR: NFR-14, NFR-17
- [ ] Stripe webhook endpoint and Google redirect URIs are set for production, the seed Admin exists and the production smoke tests pass
- [ ] Each open decision listed at the top of this file is resolved

## 3. FR/NFR to card cross-reference

| Code | Cards | Code | Cards |
|---|---|---|---|
| FR-01 | KAI-27, 52 | FR-28 | Removed, no card (forgot password is out of scope) |
| FR-02 | KAI-28, 53 | FR-29 | KAI-31, 54 |
| FR-03 | KAI-16, 51 | FR-30 | KAI-31, 53, 54 |
| FR-04 | KAI-15, 51, 59 | FR-31 | KAI-32, 64 |
| FR-05 | KAI-14 | FR-32 | KAI-41, 55 |
| FR-06 | KAI-31, 54 | FR-33 | KAI-42, 66 |
| FR-07 | KAI-33, 54 | FR-34 | KAI-45, 57 |
| FR-08 | KAI-34, 55 | FR-35 | KAI-43, 44, 61 |
| FR-09 | KAI-34, 55 | FR-36 | KAI-22, 63 |
| FR-10 | KAI-36, 55 | FR-37 | KAI-35, 58 |
| FR-11 | KAI-36, 55 | FR-38 | KAI-47 |
| FR-12 | KAI-37 | FR-39 | KAI-47, 65 |
| FR-13 | KAI-38, 55 | FR-40 | KAI-25, 65 |
| FR-14 | KAI-39, 40 | FR-41 | KAI-15 |
| FR-15 | KAI-30, 56 | FR-42 | KAI-15, 59 |
| FR-16 | KAI-45, 57 | FR-43 | KAI-26, 65 |
| FR-17 | KAI-18, 64 | FR-44 | KAI-29, 52 |
| FR-18 | KAI-26, 65 | FR-45 | KAI-20, 61 |
| FR-19 | KAI-19, 60 | FR-46 | KAI-45, 53 |
| FR-20 | KAI-20, 61 | FR-47 | KAI-48, 68 |
| FR-21 | KAI-22, 62 | FR-48 | KAI-49, 68 |
| FR-22 | KAI-19, 24, 62 | FR-49 | KAI-23, 24, 63 |
| FR-23 | KAI-21, 60 | FR-50 | KAI-46, 57, 69 |
| FR-24 | KAI-35, 66 | FR-51 | KAI-23, 62 |
| FR-25 | KAI-50, 67 | FR-52 | KAI-41 |
| FR-26 | KAI-2 | FR-53 | KAI-38, 55 |
| FR-27 | KAI-17 | | |

| Code | Cards | Code | Cards |
|---|---|---|---|
| NFR-01 | KAI-24, 27, 28, 73 | NFR-13 | KAI-2, 8 |
| NFR-02 | KAI-6, 39, 73, 78 | NFR-14 | KAI-9, 11, 13, 76, 77, 78, 80 |
| NFR-03 | KAI-52, 74 | NFR-15 | KAI-2, 78 |
| NFR-04 | KAI-30, 37, 39, 71 | NFR-16 | KAI-5, 7, 12, 13, 70, 77 |
| NFR-05 | KAI-6, 37, 39, 71 | NFR-17 | KAI-1, 3, 4, 10, 80 |
| NFR-06 | KAI-14, 51, 59 | NFR-18 | KAI-17, 40 |
| NFR-07 | KAI-37 | NFR-19 | KAI-10, 79 |
| NFR-08 | KAI-14, 45, 72 | NFR-20 | KAI-45, 57, 73 |
| NFR-09 | KAI-2, 72 | NFR-21 | KAI-44, 45, 72 |
| NFR-10 | KAI-34, 72 | NFR-22 | KAI-9, 15, 72 |
| NFR-11 | KAI-52, 53, 74 | NFR-23 | KAI-75 |
| NFR-12 | KAI-3, 73 | | |

**FR/NFR without a card:** FR-28 only, because it was removed from the scope. Every other FR and NFR has at least one card.
