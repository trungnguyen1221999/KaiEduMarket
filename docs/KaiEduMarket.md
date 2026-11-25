# KaiEduMarket — Online Course Marketplace

*Project overview*

## Project summary

| Item | Details |
| --- | --- |
| Name | KaiEduMarket |
| Type | Portfolio project: full-stack, solo, built with AI-assisted development |
| Status | Planning |
| Goal | Demonstrate production-grade backend architecture through a complete online course marketplace |
| Tech stack | .NET 10 (LTS) · PostgreSQL · React (Vite) · Next.js (App Router) · Stripe (test mode) |
| Phases / tasks | 10 phases (Phase 0–9) · 72 tasks |

## Overview

KaiEduMarket is an e-commerce platform for online courses. It lets students find and buy courses, pay for them, and then access the content they own. It also provides management tools for Admins and Instructors.

The backend is built on ASP.NET Core 10 using Clean Architecture, combined with Domain-Driven Design and CQRS. OpenIddict provides OAuth 2.0 / OpenID Connect authentication. The admin interface uses React, and the student-facing website uses Next.js. Both frontends share an API client generated from OpenAPI.

## Goals

1. Build a complete online course marketplace, not isolated technique demos: browse, cart, payment and access ownership.
2. Use Clean Architecture + CQRS as the skeleton from the very first task, not "layered first, refactor later".
3. Build a real Authorization Server with OpenIddict and configure OAuth2/OIDC properly, not just hand-rolled JWT.
4. Generate a type-safe API client with openapi-ts, shared by both frontend apps in one monorepo.
5. Protect business logic with unit tests and integration tests.
6. Deploy the whole system (1 backend + 2 frontends) to production with Docker, multi-app Nginx and CI/CD.

## Project scope

KaiEduMarket is not an internal LMS. The focus is the commercial journey: browse courses, cart, payment, and owning access.

| Bounded context | Aggregates / components |
| --- | --- |
| Catalog | Course, Category, Lesson, Instructor |
| Ordering | Cart, Order, OrderItem, Coupon |
| Payment | Payment; payment provider integration (Stripe) behind `IPaymentGateway` |
| Enrollment | Access to a course after successful payment |
| Identity | User, Role: ASP.NET Core Identity + OpenIddict |

### Architecture decisions

1. **Query side is separate from write entities.** Write model: EF Core + Aggregate. Read model: Dapper raw SQL projecting straight into DTOs, never reusing Command-side Entities.
2. **OpenIddict runs inside the API project**, not as a separate Authorization Server service. It stays standards-compliant OAuth2/OIDC with less operational complexity at this scale.
3. **Monorepo with the API client as its own package.** Turborepo + pnpm workspace; `packages/api-client` generated with `@hey-api/openapi-ts`, shared by `apps/admin` (React) and `apps/web` (Next.js).
4. **Course-selling domain** (Cart, Order, Coupon, Payment, Enrollment activated through domain events) gives real reasons for CQRS, the Outbox pattern and idempotency.
5. **Payments go through `IPaymentGateway`**, with Stripe (test mode) as the provider. Background work runs as ASP.NET Core Hosted Services.

### Solution structure

```text
backend/
  src/
    KaiEduMarket.Domain/          # Entity, Value Object, Aggregate, Domain Event
    KaiEduMarket.Application/     # Command, Query, Handler, Validator, Behavior, interfaces
    KaiEduMarket.Infrastructure/  # EF Core, Dapper, OpenIddict, Hosted Services, Stripe adapter
    KaiEduMarket.Api/             # Minimal API endpoints, Program.cs, middleware
  tests/
    KaiEduMarket.Application.UnitTests/
    KaiEduMarket.Api.IntegrationTests/
frontend/
  apps/
    admin/        # React (Vite) — Admin/Instructor management
    web/          # Next.js (App Router) — student website
  packages/
    api-client/   # @hey-api/openapi-ts, shared by both apps
  turbo.json
  pnpm-workspace.yaml
docker-compose.yml / docker-compose.prod.yml   # at the repository root
```

### Naming conventions (must stay consistent in every task)

| Type | Convention | Example |
| --- | --- | --- |
| Namespace | `KaiEduMarket.{Layer}` | `KaiEduMarket.Application` |
| Command | `{Verb}{Entity}Command` | `CreateCourseCommand`, `CheckoutCommand` |
| Command Handler | `{CommandName}Handler` | `CreateCourseCommandHandler` |
| Query | `Get{Entity}Query` / `Get{Entity}ListQuery` | `GetCourseDetailQuery`, `GetCoursesListQuery` |
| Validator | `{CommandName}Validator` | `CreateCourseCommandValidator` |
| Domain Event | `{Entity}{PastTenseVerb}Event` | `CourseOrderedEvent`, `OrderPaidEvent` |
| Repository | `I{Aggregate}Repository`: interface in Application, implementation in Infrastructure | `ICategoryRepository` |
| Endpoint route | `/api/v1/{plural-entity}` | `/api/v1/courses` |
| Business error | `{Entity}{ErrorType}Exception`, mapped to ProblemDetails in Api | `CourseNotFoundException` |

### Guidelines for AI-assisted implementation

- This document is the canonical outline: when asked to implement "Task x.y" or "Phase n", take the name, main content and deliverable from the tables below. Do not ask again for information already here.
- Task numbers and names are fixed.
- Before implementing a task, review the previous task in the same phase (and any task referenced from another phase) so the code stays continuous: the code of task N is the foundation for task N+1.
- Keep the KaiEduMarket domain and the `KaiEduMarket.*` namespaces; follow the naming conventions table.
- When reusing a concept introduced earlier, reference it ("introduced in task X.Y, now replaced by the proper approach") instead of redoing it.
- The deliverable is the definition of done: it must actually run.

## Phases

| Phase | Topic | Tasks |
| --- | --- | --- |
| 0 | Architecture foundation and project setup | 10 |
| 1 | Catalog: Course, Lesson, Instructor | 10 |
| 2 | Order and Payment | 9 |
| 3 | Identity: OpenIddict Authorization Server | 9 |
| 4 | API finalization and OpenAPI-first | 5 |
| 5 | Monorepo and API client codegen | 4 |
| 6 | React Admin | 6 |
| 7 | Next.js Student Site | 7 |
| 8 | Testing | 4 |
| 9 | Production | 8 |
| **Total** |  | **72** |

### Phase 0 — Architecture foundation and project setup

Goal: build the Clean Architecture + CQRS skeleton running end to end, with one use case through all four layers from the start instead of refactoring at the end.

| Task | Main content | Deliverable |
| --- | --- | --- |
| 0.1 System overview and architecture map | The whole system: Clean Architecture + CQRS backend, OpenIddict, React Admin, Next.js, monorepo. Big-picture diagram. | System architecture diagram used throughout the project |
| 0.2 Initialize the Clean Architecture solution | Create the Domain, Application, Infrastructure and Api projects with the correct dependency direction. | `KaiEduMarket.sln` with four empty projects that build; references point inward |
| 0.3 Domain layer: Entity, Value Object, Aggregate Root | Entities with identity, immutable Value Objects compared by value, Aggregate Root as the single entry point that protects invariants. First aggregate: Category. | Category aggregate + unit test for its invariant (name is not empty) |
| 0.4 CQRS with MediatR: first Command | Set up MediatR; `CreateCategoryCommand` + Handler. CQRS is the skeleton from phase 0, not something added later. | `CreateCategoryCommand` runs through MediatR and logs to the console |
| 0.5 FluentValidation pipeline behavior | `ValidationBehavior<TRequest,TResponse>` runs before every Handler; validation lives in one place. | `CreateCategoryCommandValidator` automatically returns a structured 400 |
| 0.6 Infrastructure: EF Core DbContext (write model) | `AppDbContext`, connection string, DI. Implement `ICategoryRepository` in Infrastructure so Application never knows EF Core. | `CategoryRepository` done; the Handler saves to PostgreSQL |
| 0.7 Api layer: first Minimal API endpoint | `POST /api/v1/categories` with an endpoint group. Flow: Endpoint → MediatR → Validation → Handler → Repository → PostgreSQL. | Working endpoint called from Scalar/Postman, returns 201 Created |
| 0.8 Separate query side with Dapper | `GetCategoriesQuery` with Dapper raw SQL: Commands optimize integrity, Queries optimize read speed. | `GET /api/v1/categories` through Dapper, with timing compared to EF Core |
| 0.9 Global error handling and ProblemDetails | Exception middleware in Api following RFC 7807; domain exceptions (`CategoryNotFoundException`) mapped to HTTP status codes. | Every error returned as consistent ProblemDetails |
| 0.10 Docker Compose dev environment | PostgreSQL and Redis via Docker Compose; verify phase 0 end to end on real infrastructure. | `docker compose up`, Category CRUD works on real PostgreSQL |

### Phase 1 — Catalog: Course, Lesson, Instructor

Goal: apply the phase 0 skeleton to the Course aggregate and repeat the CQRS pattern until it becomes routine.

| Task | Main content | Deliverable |
| --- | --- | --- |
| 1.1 Course aggregate domain model | Course contains Lessons (child entities) and Pricing (Value Object). Invariant: a Course needs at least one Lesson to be published; it lives in Domain, not in validation. | Course, Lesson, Pricing + unit tests for the publish invariant |
| 1.2 CreateCourse and UpdateCourse commands | Only the owning Instructor may edit (temporary InstructorId check in the Handler, replaced in 3.8). Second repetition of the pattern. | `CreateCourseCommand`, `UpdateCourseCommand` |
| 1.3 Lesson management inside Course | Add, edit, remove and reorder Lessons through `Course.AddLesson(...)` and similar methods, never by updating the Lesson table directly. | Lesson commands that cannot change lessons outside the aggregate |
| 1.4 EF Core configuration for a complex aggregate | Owned type for Pricing, one-to-many Course–Lesson, cascade delete. | `CourseConfiguration.cs`, clean migration |
| 1.5 Migration workflow in Clean Architecture | Migrations in Infrastructure, connection string in Api → `IDesignTimeDbContextFactory`. Seed Categories and Courses. | `dotnet ef migrations add` runs from Infrastructure; seed data applied on `docker compose up` |
| 1.6 Query side: paginated, filtered, sorted course list | Dapper OFFSET/FETCH, category filter, sort by price or date. Compare with EF Core LINQ using `EXPLAIN ANALYZE`. | `GetCoursesQuery` with pagination, filter and sort, plus a real benchmark |
| 1.7 Query side: course detail and avoiding N+1 | Dapper multi-mapping loads Course + Lessons + Instructor in one round trip. | `GetCourseDetailQuery` using a single SQL statement |
| 1.8 Course image upload | S3-compatible object storage (MinIO via Docker Compose). Presigned URLs so clients upload directly. | `UpdateCourseThumbnail`, MinIO stores images, presigned URL returned |
| 1.9 Category and Instructor management | Consolidation: Category CRUD and Instructor profile following the 1.1–1.8 pattern. | Complete Category and Instructor CRUD |
| 1.10 Unit tests for CQRS Handlers | Test early: mock repository interfaces and see how much easier Handlers are to test than controllers. | Unit tests for `CreateCourseCommandHandler`, `UpdateCourseCommandHandler` |

### Phase 2 — Order and Payment

Goal: turn Catalog into a selling platform: Cart, Order, Stripe payment, and data consistency around payment.

| Task | Main content | Deliverable |
| --- | --- | --- |
| 2.1 Order domain design: Cart, Order, OrderItem, Coupon | Boundary between Cart (mutable, belongs to a User) and Order (immutable once created, a historical record); why they are separate aggregates. | Cart, Order, OrderItem, Coupon |
| 2.2 AddToCart and Checkout commands | `AddToCartCommand`; `CheckoutCommand` converts a Cart into an Order and raises `CourseOrderedEvent`, preparing for the Outbox in 2.6. | AddToCart → Checkout creates an Order in Pending status |
| 2.3 Coupon and pricing rules | Discount Value Object, lightweight Specification pattern (percentage, expiry, course restriction). | `ApplyCouponCommand` computes the correct final price |
| 2.4 Payment request with Stripe Checkout Session | `IPaymentGateway` abstraction with a Stripe adapter in Infrastructure. `InitiatePaymentCommand` creates a Stripe Checkout Session linked to the Order (order reference in metadata) using idempotency keys. `GetOrderPaymentStatusQuery` for frontend polling. | `InitiatePaymentCommand` returns a valid Checkout URL; payment status endpoint works |
| 2.5 Secure Stripe webhook handling | The webhook is the single source of truth. Verify `Stripe-Signature` (HMAC-SHA256 with timestamp tolerance), deduplicate by event id, atomic UPDATE Pending → Paid matching order reference, amount and currency. | Webhook endpoint verifies the signature; Order becomes Paid exactly once even if called repeatedly |
| 2.6 Outbox pattern | Order Paid and Enrollment creation must stay consistent; what if the process crashes in between? Write the event to an Outbox table in the same transaction and process it asynchronously. | `OutboxMessage`; Outbox write in the same transaction as OrderPaid |
| 2.7 Background job with Hosted Service | A hosted service reads the Outbox, creates Enrollments and sends the confirmation email. | Periodic job processes the Outbox; Enrollment created automatically after payment |
| 2.8 Query side: order history and Instructor revenue | Separate read model for reporting, not touching the write model. Dapper aggregates by Instructor and date range. | `GetOrderHistoryQuery`, `GetInstructorRevenueQuery` |
| 2.9 Idempotency and concurrency in Checkout | Race condition when pressing pay twice. Idempotency key on `CheckoutCommand`, optimistic concurrency (RowVersion) on Order. | Checkout is safe under duplicate calls, with a race-condition test |

### Phase 3 — Identity: OpenIddict Authorization Server

Goal: the hardest phase. Build a real Authorization Server with OpenIddict instead of self-signed JWTs.

| Task | Main content | Deliverable |
| --- | --- | --- |
| 3.1 OAuth2 and OpenID Connect design | AuthN vs AuthZ. Authorization Code + PKCE (required for SPAs) and Client Credentials. Authorization Server / Resource Server / Client roles. | OAuth2 flow diagram for the project (React Admin, Next.js, background job) |
| 3.2 Set up OpenIddict server | Token, authorize and userinfo endpoints; ASP.NET Core Identity as the user store. OpenIddict manages token lifetime, clients and scopes. | OpenIddict running inside the Api project, `/connect/token` working |
| 3.3 Authorization Code + PKCE flow for the SPA | Login redirect, `code_verifier` / `code_challenge`, exchange the code for an access token (reused in 6.2). | Client for the React Admin, tested with Postman/curl |
| 3.4 Client Credentials flow | The background job (2.7) calls internal APIs securely without user context. | Client for the background job obtains a token and calls the API |
| 3.5 Custom claims and scopes | Put Role and InstructorId into the access token through claim destinations. | Access token with the correct claims, checked on jwt.io |
| 3.6 Refresh tokens and revocation | Centralized token revocation through OpenIddict. | Refresh token works; revoked on logout |
| 3.7 Policy-based authorization | Admin / Instructor / Student policies based on the claims from 3.5. | `[Authorize(Policy = "InstructorOnly")]` works on Course endpoints |
| 3.8 Resource-based authorization | An Instructor can only edit their own Course; replaces the temporary check from 1.2 with an `IAuthorizationHandler`. | `CourseOwnerRequirement` + Handler; `UpdateCourseCommand` blocks correctly |
| 3.9 CORS and API security for multiple clients | Per-origin CORS for Admin and Next.js, HTTPS, security headers. | CORS correct, tested from both origins |

### Phase 4 — API finalization and OpenAPI-first

Goal: standardize the OpenAPI schema before generating clients in phase 5.

| Task | Main content | Deliverable |
| --- | --- | --- |
| 4.1 .NET 10 built-in OpenAPI | Annotate endpoints (WithName, Produces, tags) so the schema is typed correctly; this decides TypeScript quality in phase 5. | Complete, correctly typed `openapi.json` |
| 4.2 Scalar UI | Configure Scalar and test the OAuth2 flow directly in the UI. | `/scalar` can test authenticated API calls |
| 4.3 API versioning | URL segment versioning `/api/v1/...` for two long-lived frontends. | All endpoints under `/api/v1` |
| 4.4 Rate limiting | Protect Checkout and Payment from spam with .NET 10 rate limiting. | Rate limit policies on the payment endpoint group |
| 4.5 Standardize responses and errors | Review every endpoint from phases 0–3; consistent response envelope and ProblemDetails everywhere. | Review checklist complete; schema ready for client generation |

### Phase 5 — Monorepo and API client codegen

Goal: one generated, type-safe API client shared by both frontend apps.

| Task | Main content | Deliverable |
| --- | --- | --- |
| 5.1 Set up the Turborepo monorepo | `apps/` (admin, web) + `packages/` (api-client), pnpm workspace, `turbo.json` pipeline. | `kaiedumarket-frontend` monorepo; clean `pnpm install` |
| 5.2 Generate the API client with @hey-api/openapi-ts | Read `openapi.json` and generate a type-safe client plus React Query hooks; document the output structure. | `packages/api-client` builds successfully |
| 5.3 Automate client regeneration | A `generate:client` script to run whenever the backend API changes. | `pnpm generate:client` updates the whole client |
| 5.4 End-to-end type-safe API call demo | Change a field on `CourseDto` → regenerate → compile errors appear in both admin and web. | Demo of compile errors showing up in both apps at once |

### Phase 6 — React Admin

Goal: an Admin/Instructor interface for managing catalog content, orders and revenue.

| Task | Main content | Deliverable |
| --- | --- | --- |
| 6.1 Set up React (Vite) in the monorepo | `apps/admin` with Vite, importing `api-client` as a workspace dependency. | `pnpm dev` runs; one unauthenticated API call succeeds |
| 6.2 OIDC authentication for the SPA | `react-oidc-context` + OpenIddict (Code + PKCE from 3.3), silent renew, protected routes. | End-to-end admin login using OIDC |
| 6.3 CRUD UI: Category, Course, Lesson | React Query with api-client hooks; forms use the ProblemDetails error shape (4.5). | Management UI for Category, Course and Lesson |
| 6.4 Order management and revenue dashboard | Reuse the queries from 2.8; basic revenue chart. | Order list page + revenue dashboard |
| 6.5 Course image upload from the admin UI | Presigned URL (1.8), upload straight to MinIO from the browser. | Working image upload from the UI |
| 6.6 Error and loading states | Parse ProblemDetails into consistent toasts; skeletons with React Query. | Consistent error and loading UX across the app |

### Phase 7 — Next.js Student Site

Goal: the student-facing storefront: browse, buy, and learn.

| Task | Main content | Deliverable |
| --- | --- | --- |
| 7.1 Set up Next.js App Router in the monorepo | `apps/web` sharing `api-client`; calling the API from Server Components vs Client Components. | `apps/web` calls the API from a Server Component |
| 7.2 Course listing page (SEO) | ISR for the listing using `GetCoursesQuery` (1.6). | `/courses` server-rendered with basic SEO metadata |
| 7.3 Course detail page | SSR + `generateMetadata` per Course using `GetCourseDetailQuery` (1.7). | `/courses/[slug]` with correct SEO per Course |
| 7.4 OIDC authentication for Next.js | Server-side session (route handler), no tokens in localStorage; trade-offs versus the SPA approach (6.2). | Student login with a secure server-side session |
| 7.5 Cart and checkout flow | Client Component cart, Server Action calling `CheckoutCommand` (2.2), redirect to Stripe Checkout in test mode (2.4), return page polling payment status. | Complete purchase flow from cart to payment |
| 7.6 "My courses" page | Route protected by the Enrollment created in 2.7. | `/my-courses` lists exactly the purchased courses |
| 7.7 Lesson player | The API checks Enrollment before returning Lesson content, not just hiding it in the UI. | Unauthorized access blocked even when calling the API directly |

### Phase 8 — Testing

Goal: automated tests that protect business logic, the database layer and the payment flow.

| Task | Main content | Deliverable |
| --- | --- | --- |
| 8.1 Unit tests for CQRS Handlers | Extend 1.10: test the Course and Order Handlers, mocking only repositories. | Unit tests for the main Handlers, running in CI |
| 8.2 Unit tests for Domain logic | Test aggregate invariants and Value Objects as pure code (1.1, 2.3). | Domain unit tests running in milliseconds |
| 8.3 Integration tests with WebApplicationFactory + Testcontainers | Real PostgreSQL container; catches migration and SQL problems that mocks miss. | Integration tests for Course CRUD and Checkout |
| 8.4 Payment webhook flow tests | Fake payment gateway and signed webhook payloads; test webhook idempotency (2.5): call twice, the Order becomes Paid once. | Race-condition tests for the webhook; Outbox and Enrollment never duplicated |

### Phase 9 — Production

Goal: ship the whole system to production with automated delivery and observability.

| Task | Main content | Deliverable |
| --- | --- | --- |
| 9.1 Dockerize the backend | Multi-stage .NET 10 build with an optimized image. | Production backend Dockerfile |
| 9.2 Dockerize the frontends | React → static files served by Nginx; Next.js standalone output. | Dockerfiles for `apps/admin` and `apps/web` |
| 9.3 Full-stack Docker Compose | API + Admin + Web + PostgreSQL + Redis + Seq in `docker-compose.prod.yml`. | `docker compose -f docker-compose.prod.yml up` runs the whole system |
| 9.4 Nginx reverse proxy for multiple apps | Route by subdomain: api, admin, www. | Nginx routes all three subdomains correctly |
| 9.5 Let's Encrypt SSL for multiple domains | Certbot for three subdomains with auto-renew. | HTTPS on all three subdomains |
| 9.6 CI/CD with GitHub Actions | Build and deploy three services; the phase 8 test suite must pass before deploy. | Workflow test → build → deploy on merge to main |
| 9.7 Serilog + Seq production logging | Structured logging; query logs during incidents. | Centralized logs searchable by CorrelationId |
| 9.8 Go-live checklist and rollback plan | Database backup, verify the Stripe webhook endpoint in production, DNS; rollback plan. | Reusable go-live checklist |
