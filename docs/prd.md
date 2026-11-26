# PRD — KaiEduMarket

Sources: project input, answers from the product owner (2026-11-25), the Vietnamese reference PRD supplied by the product owner, and [KaiEduMarket.md](KaiEduMarket.md) (outline; MVP scope follows the reference PRD, and where the reference differs from the outline the reference wins, except that payment uses Stripe instead of VietQR, see [decision log](decision-logs/2026-11-25-payment-via-stripe-test-mode.md)). Anything lacking information is tagged `[NEEDS CLARIFICATION → OQ-xx]` and collected in section 7. NFR figures were proposed by the PO "per industry standard" under the product owner's delegation and have not been checked against real needs.

## 1. Context & Problem Statement

KaiEduMarket is a website that sells online courses. Many people have content to teach (independent Instructors) but nowhere to sell it to online Students. Students need one place to find a course, buy it and start learning right away.

The focus is the commercial journey: browse courses → cart → payment → access granted. This is not an internal LMS that manages learning.

The part most likely to go wrong is payment and access granting. An order that is paid but has no learning access, or a payment event delivered twice that makes an order be processed twice, are the most serious defects; the FR/NFR on Order, Payment and Enrollment exist to prevent them.

Consequences of not solving it: Instructors have no sales channel and Students struggle to find courses (no figures yet).

In this phase payments run through Stripe in test mode only (no real money); order activation is driven by the Stripe webhook (see FR-10, FR-12).

## 2. Target users

| Persona | Main behavior | Technical level |
|---|---|---|
| Student | Wants to learn programming or other skills. Finds and browses courses, previews, adds to cart, applies a coupon, pays on Stripe, watches videos; signs in with a Google account. | Basic computer skills |
| Instructor (several independent people) | Has video content. Registers like a Student and is approved as Instructor by an Admin; updates the profile, creates own courses and lessons, submits them for approval, views own revenue and share. | Basic computer skills; trained outside programming, not a developer |
| Admin | Approves Instructors and courses, edits any course, manages Category/Coupon, handles orders, approves revenue shares and creates payout vouchers for Instructors, views orders and revenue. The first account is created by seeding. | Expert |

The three roles come from the authorization policies in the outline (Task 3.7) and the product owner's answers.

## 3. Scope

| In scope (MVP) | Out of scope |
|---|---|
| Student web (Next.js, SEO): list, keyword search, detail, preview, cart, coupon, checkout, Stripe payment, "My courses", order history, video playback | Ratings, comments |
| Management app (React) for Admin/Instructor: Category, Course, Lesson, Instructor, Coupon, Order, course approval, revenue dashboard, image and video upload | Refunds |
| OAuth2/OIDC sign-in: Student and Instructor via Google SSO; first Admin created by seeding, with password change | Mobile app |
| Payment: Stripe Checkout (test mode), signed webhook activates the order, abnormal orders wait for Admin | Multi-language; certificates; multi-currency |
| Revenue sharing: recorded by ratio, Admin approves, Admin creates payout vouchers for accounting to transfer money | Live-mode (real-money) Stripe payments |
| Lesson video (mp4, max 1 GB) kept in a permission-protected static folder, encrypted with ffmpeg by a background worker, streamed | Forgot password |
| Email via Resend (free plan): registration, order paid | Separate email verification step beyond Google |
| | Automatic money transfer to Instructors (accounting transfers outside the system) |
| | Storing Instructor bank accounts in the system (accounting keeps them) |

Technical constraints (input): backend ASP.NET; admin in React; Student web in Next.js optimized for SEO. Non-technical (deadline, budget, team): N/A per input.

## 4. Functional Requirements

| Code | Group | Behavior (what the user does → how the system responds) | Notes |
|---|---|---|---|
| FR-01 | Catalog | Visitor/Student opens `/courses` → system returns the list of published courses, paginated, filterable by Category, sortable by price or date | Outline Tasks 1.6, 7.2. Only courses approved by an Admin (FR-36) appear |
| FR-02 | Catalog | Visitor/Student opens `/courses/[slug]` → system shows the course information, price, the Lesson list (preview Lessons marked) and the Instructor, with per-course SEO metadata | Outline Tasks 1.7, 7.3 |
| FR-03 | Auth | Student clicks sign in on the web → is redirected to sign in with a Google account (SSO) and returns to the web with a session; on first sign-in a Student account is created; without signing in the Student cannot reach the cart, `/my-courses` or the learning pages | Outline Task 7.4 |
| FR-04 | Auth | Admin/Instructor signs in to the management app via OIDC → reaches the management pages for their role; signing out revokes the token | Outline Tasks 6.2, 3.6. Instructor uses Google like a Student; Admin signs in with email + password, the account is created by seeding |
| FR-05 | Auth | A user calls an API outside their role (Admin/Instructor/Student) → system rejects it | Outline Task 3.7. The detailed permission matrix belongs to architecture |
| FR-06 | Cart | Student adds a course to the cart → that Student's own cart is updated | Outline Task 2.2. An already-purchased course is rejected (FR-30) |
| FR-07 | Coupon | Student enters a coupon in the cart → system recalculates the final price by discount percentage, expiry and course restriction; an expired or inapplicable coupon returns a clear error | Outline Task 2.3. Coupons are created by Admin (FR-31) |
| FR-08 | Order | Student clicks Checkout → system turns the cart into an Order with status Pending and the cart is no longer used for that order | Outline Task 2.2. Order statuses: Pending, On hold, Paid, Cancelled, Expired; Pending = just created and awaiting payment, On hold = order with short/over payment or late payment waiting for Admin |
| FR-09 | Order | Student clicks Checkout twice in a row (same idempotency key) → exactly 1 Order is created | Outline Task 2.9 |
| FR-10 | Payment | Student chooses to pay a Pending Order → system creates a Stripe Checkout Session (test mode) for that Order, with the order reference in the session metadata and an idempotency key, and redirects the Student to the Stripe-hosted payment page | Outline Task 2.4; replaces the VietQR flow of the reference PRD ([decision log](decision-logs/2026-11-25-payment-via-stripe-test-mode.md)). Prices and payments are in EUR (€), single currency ([decision log](decision-logs/2026-11-25-single-currency-eur.md)) |
| FR-11 | Payment | The payment return page polls the order status → system returns the current status of the Order; when it is Paid, the web moves the Student to the next step | Outline Tasks 2.4, 7.5 |
| FR-12 | Payment | Stripe sends a payment-succeeded event with a valid `Stripe-Signature` for an unpaid Order that is still valid (status Pending or On hold), with matching order reference, amount and currency → Order becomes Paid; the same Stripe event id delivered again is processed only once and the Order is Paid only once; a missing or invalid signature is rejected and changes no data; the webhook returns 200 on success, 400 on business or signature errors, 500 on server errors; the body of error responses (400, 500) has `errorCode` and `errorMessage` | Outline Task 2.5 (webhook is the single source of truth). The list of `errorCode` values is defined by architecture. Events for Expired or Cancelled orders: see FR-53 |
| FR-13 | Payment | Stripe reports an amount or currency different from the Order → system does not set Paid, moves the Order to On hold, records the difference, returns 400 with an `errorCode` and `errorMessage` describing the mismatch, and the Order waits for Admin (FR-33) | Product owner decision. Stripe retries non-2xx deliveries; repeats are deduplicated by event id (NFR-07). The `errorCode` value is defined by architecture |
| FR-14 | Enrollment | An Order becomes Paid (from the webhook or by Admin) → system automatically creates an Enrollment for each course in the order (exactly once) and sends an order-paid email via Resend with order code, course list, total and a link to `/my-courses` | Outline Tasks 2.6, 2.7 (Outbox + background job). Email text drafted by PO |
| FR-15 | Enrollment | Student opens `/my-courses` → sees exactly the courses they bought | Outline Task 7.6 |
| FR-16 | Learning | Student opens a lesson → system lets them watch the video if they have an Enrollment (latest approved version), even when the course is hidden from the public; without an Enrollment it is rejected (except preview Lessons, FR-46), including when calling the API or the video file URL directly | Outline Task 7.7; permissions also protect files in the static folder ([decision log](decision-logs/2026-11-25-lesson-access-requires-login-and-enrollment.md)) |
| FR-17 | Admin | Admin creates/edits/deletes a Category in the management app → the Category list is updated | Outline Tasks 1.9, 6.3 |
| FR-18 | Admin | Admin edits or deletes an Instructor profile → the change shows on the related courses | Outline Task 1.9. The profile is created when Admin approves the Instructor (FR-40) |
| FR-19 | Admin | Instructor/Admin creates and edits a course (information, price) → the course is saved as Unpublished | Outline Task 1.2 |
| FR-20 | Admin | Instructor/Admin adds, edits, deletes and reorders Lessons in a course → the Lesson order is updated | Outline Task 1.3 |
| FR-21 | Admin | Instructor submits a course for approval → if the course has no Lesson yet it is rejected with the reason; otherwise the course moves to Pending approval | Outline Task 1.1 (invariant ≥ 1 Lesson), with an approval step added (FR-36) |
| FR-22 | Admin | Instructor edits a course that is not theirs → system rejects it; Admin can edit any course and Admin changes need no approval; Instructor edits their own Published course → the course returns to Pending approval, visitors do not see the course until Admin approves, and Students who already bought it keep watching the latest approved version | Outline Task 3.8. Admin editing an Instructor's course also needs no approval, inferred from "Admin publishing needs no approval" |
| FR-23 | Admin | Instructor/Admin picks a thumbnail for a course → the image is uploaded straight to storage via a presigned URL and shown on the course | Outline Tasks 1.8, 6.5 |
| FR-24 | Admin | Admin views the Order list in the management app → sees order history and statuses (including abnormal orders) | Outline Tasks 2.8, 6.4 |
| FR-25 | Admin | Admin/Instructor views the revenue dashboard → sees revenue per Instructor and chosen date range; an Instructor sees only their own, with their own share and balance | Outline Tasks 2.8, 6.4; Instructor sees the balance (product owner confirmed) |
| FR-26 | Error | Client sends invalid data → system returns a structured 400 per field; every other error also follows a consistent ProblemDetails format | Outline Tasks 0.5, 0.9, 4.5 |
| FR-27 | Auth | A Student signs in with Google for the first time and the account is created → system immediately sends a welcome email via Resend saying the account was created with that Google email, with a link to `/courses`; there is no separate email verification step | Timing set by product owner, text drafted by PO |
| FR-28 | Auth | [REMOVED] Forgot password: no longer in scope | Code kept so numbers are not reassigned |
| FR-29 | Cart | Student removes a course from the cart → the cart is updated and the final price recalculated | Product owner confirmed |
| FR-30 | Cart | A signed-in Student opens a course they already bought → sees a "Start learning" button instead of the buy button; adding that course to the cart or checking out again is rejected (each course can be bought once) | Product owner confirmed. A course inside an unpaid order past its deadline is left alone and not counted as bought (FR-52 cancels the order automatically) |
| FR-31 | Coupon | Admin creates and manages Coupons (discount %, expiry, course restriction) in the management app → Students can use them in FR-07 | Product owner confirmed: Admin only |
| FR-32 | Order | An Order still unpaid when its Stripe Checkout Session expires (session lifetime: 30 minutes) → system sets its status to Expired | Replaces the 15-minute limit of the reference PRD ([decision log](decision-logs/2026-11-25-order-expiry-follows-stripe-session.md)). 30 minutes is Stripe's allowed minimum, to verify with Stripe. Money arriving after expiry waits for Admin (FR-33) |
| FR-33 | Order | Admin opens an order in any status (including short payment, over payment, Expired) and chooses to set it to Paid or Cancelled → the order status changes as chosen; Paid creates the Enrollment (FR-14); Cancelled on an order that already has an Enrollment revokes the learning access | |
| FR-34 | Learning | A Student with an Enrollment clicks a Lesson → the video streams on the web | Video is stored as a file in the web's static folder |
| FR-35 | Learning | Instructor/Admin uploads a video for a Lesson → system accepts only mp4 files up to 1 GB (other or larger files are rejected), a background worker encrypts it with ffmpeg and stores it in the static folder; while processing the Lesson shows a "processing" status so Students wait; if ffmpeg fails the Lesson shows an error message with a button to report the error to Admin (FR-50) | |
| FR-36 | Admin | Admin approves a course that is pending approval → the course is published and appears at `/courses`; until approved it is not publicly visible | Product owner decision. Rejection: FR-49. Admin publishing a course needs no approval |
| FR-37 | Order | Student opens the order history → sees their own orders with statuses | Product owner confirmed |
| FR-38 | Revenue | An Order becomes Paid → system automatically computes each Instructor's revenue share for each course in the order using that Instructor's own ratio if set, otherwise the general ratio in system configuration; the ratio is copied into the Order when the Order becomes Paid and never changes afterwards; the share is recorded as pending Admin approval | |
| FR-39 | Revenue | Admin sets or clears a custom ratio for an Instructor (agreed with that Instructor) → it affects only Orders that become Paid after the change, Paid Orders are unchanged; clearing it returns to the general ratio | |
| FR-40 | Auth | Admin approves a registered user as Instructor (assigns the role) → that person can use the management app with Instructor permissions and an Instructor profile is created | |
| FR-41 | Auth | When the system is first initialized (seeding) → it creates one Admin account with a random password and writes the password to a secret file (e.g. `secret.json`) outside source control | Seed Admin email: `trungnguyen1221999@gmail.com`, display name Kai (product owner decision) |
| FR-42 | Auth | Admin changes their own password → the next sign-in uses the new password | Product owner said the seed password will be changed later |
| FR-43 | Admin | Instructor updates their own Instructor profile → the new information shows on their courses | Product owner confirmed; editing someone else's profile is rejected |
| FR-44 | Catalog | Visitor/Student types a keyword to search courses → system searches title, description and course content with PostgreSQL full-text search and returns matching published courses, paginated; typing without diacritics still matches names with diacritics | Diacritic-insensitive matching: product owner confirmed |
| FR-45 | Learning | Instructor/Admin marks a Lesson as preview → the Lesson shows a preview label on the course page | Product owner: preview where a video allows it. Admin or the Instructor who owns the course can mark it (product owner confirmed) |
| FR-46 | Learning | A visitor/Student who has not bought opens a preview Lesson → the video plays; a non-preview Lesson is rejected | The only exception to FR-16 and NFR-21. Visitors who are not signed in can also preview (product owner confirmed) |
| FR-47 | Revenue | Admin approves a pending share → the share is added to that Instructor's balance | "Instructor account" is the balance inside the system (product owner confirmed) |
| FR-48 | Revenue | Admin chooses an amount and clicks pay for an Instructor → system creates a payout voucher (Instructor, amount, time, creator) for accounting to transfer money outside the system; an amount above the Instructor's balance is rejected; the system has no accounting confirmation step and does not store Instructor bank accounts | Voucher not exceeding the balance: product owner confirmed |
| FR-49 | Admin | Admin rejects approval of a course and enters a reason (required) → the course status becomes Rejected and the course is hidden from visitors and the Instructor can see the reason; Students who already have an Enrollment keep watching the latest approved version; a new version is shown only after approval | |
| FR-50 | Learning | A Student who sees a video error message clicks "Send error report" → the report with the related Lesson appears on the Admin error report screen | The Student sees the button and Admin receives it on the error report screen (product owner confirmed) |
| FR-51 | Admin | An Instructor whose course is Rejected clicks "Resubmit" → the course returns to Pending approval; while waiting for the result the Instructor needs to do nothing else | |
| FR-52 | Order | An Expired order that Admin has not handled 1 hour after it became Expired → system automatically sets it to Cancelled | |
| FR-53 | Payment | A Stripe payment event arrives for an Expired or Cancelled Order → system still records the payment, the Order moves to On hold for Admin review (FR-33); no Enrollment is created; the webhook returns 200 because the event was recorded | |

## 5. Non-Functional Requirements

| Code | Type | Requirement | Notes |
|---|---|---|---|
| NFR-01 | Performance | Course list and detail API: p95 ≤ 300 ms at 100 requests/second | Industry-standard figure (PO proposal) |
| NFR-02 | Performance | From an Order becoming Paid to the Enrollment being created: ≤ 30 seconds at p95 | Relates to FR-14; depends on the background job interval. PO proposal |
| NFR-03 | Performance | `/courses` and `/courses/[slug]` reach LCP ≤ 2.5 seconds (p75, mobile network) | Core Web Vitals "good" threshold |
| NFR-04 | Data integrity | An Order becomes Paid exactly once even if the webhook is called repeatedly or concurrently; an Enrollment is never duplicated | Race-condition tests required (outline Tasks 2.5, 2.9, 8.4) |
| NFR-05 | Data integrity | Writing Order Paid and writing the Enrollment-granting event happen in one transaction; a crash in between never loses learning access | Outbox pattern (outline Task 2.6) |
| NFR-06 | Security | Sign-in follows OAuth2/OIDC: Authorization Code + PKCE for the SPA and the web; the Next.js web keeps no token in localStorage (server-side session) | Outline Tasks 3.1–3.3, 7.4 |
| NFR-07 | Security | The payment webhook accepts only requests with a valid `Stripe-Signature` (HMAC-SHA256 with timestamp tolerance) and deduplicates by Stripe event id; missing or invalid signatures are rejected | Outline Task 2.5. Replaces the `X-API-Token` hook protection of the reference PRD |
| NFR-08 | Security | Permissions are checked in the API, not only hidden in the UI: Enrollment for Lesson video, ownership for editing courses | Outline Tasks 3.8, 7.7 |
| NFR-09 | Security | All traffic goes over HTTPS; CORS allows only the origins of the management app and the web; security headers are set | Outline Tasks 3.9, 9.5 |
| NFR-10 | Security | Rate limiting on the checkout/payment endpoint group: at most 10 requests/minute/user, beyond that return 429 | Outline Task 4.4. PO proposal |
| NFR-11 | SEO | Public pages render on the server (SSR/ISR), each course page has its own metadata; Lighthouse SEO score ≥ 90 | The input's "Next.js optimized for SEO" constraint. Threshold is a PO proposal |
| NFR-12 | Scalability | Read side separated from write side (write: EF Core + Aggregate; read: Dapper into DTOs); handles 10,000 accounts and 500 concurrent users on 1 API instance | Architecture decision in KaiEduMarket.md. Scale is a PO proposal |
| NFR-13 | Scalability | API versioned by URL `/api/v1/...` with an OpenAPI schema; both frontends share an API client generated from the schema | Outline Tasks 4.1, 4.3, 5.2 |
| NFR-14 | Uptime | Target uptime 99% per month (at most about 7.3 hours of downtime/month) | Product owner decision |
| NFR-15 | Operations | Structured logs, queryable by CorrelationId during incidents | Outline Task 9.7 |
| NFR-16 | Quality | Business logic (Handlers, Domain) has unit tests, line coverage ≥ 70% for Domain and Application; checkout and course CRUD have integration tests against a real PostgreSQL; tests must pass before deploy | Outline Phase 8, Task 9.6. Coverage threshold is a PO proposal |
| NFR-17 | Technical constraint | Backend ASP.NET; admin in React; web in Next.js 16; database PostgreSQL 18; mediator uses the Mediator library (martinothamar, MIT) instead of MediatR | Product owner decision; differs from KaiEduMarket.md, which names MediatR |
| NFR-18 | Operations | Registration and order-paid emails are sent via Resend free plan | Product owner decision; the forgot-password email was dropped. Check the free-plan quota with Resend before going live |
| NFR-19 | Uptime | On an incident: RPO ≤ 24 hours (back up the database and video files at least once a day), RTO ≤ 4 hours | Product owner asked for industry standard; figures are a PO proposal |
| NFR-20 | Performance | A video starts playing within ≤ 3 seconds (p95) after clicking watch | PO proposal |
| NFR-21 | Security | Lesson videos are encrypted with ffmpeg; video files in the static folder are reachable only by people with an Enrollment (and the Admin/owning Instructor); others are rejected even if they know the URL; the only exception is preview Lessons | Product owner decision: must be permission-protected. How belongs to architecture |
| NFR-22 | Security | The seed Admin password is generated randomly at run time and written to a secret file excluded from source control (e.g. `secret.json` in `.gitignore`), never in a committed file; Stripe API keys and the webhook signing secret are also not in committed files; passwords are stored hashed | Product owner chose a secret file for the seed password; the Stripe secrets and hashing are the minimum level proposed by PO |
| NFR-23 | Usability | The Instructor flows (update profile, create course and Lessons, upload video, submit for approval) are usable through the UI, with no command line or technical knowledge | Product owner: Instructors have basic computer skills, not developers. Measure proposed by PO: try with ≥ 3 real Instructors, each completing the flow on the first attempt without direct support |

## 6. Success Metrics

The product owner does not need business targets yet; only measurable technical indicators are kept.

| Metric | How measured | Target |
|---|---|---|
| Paid orders with exactly 1 Enrollment per course | Reconcile Paid Orders with Enrollments | 100% (0 missing, 0 duplicate) |
| Order becoming Paid twice from a repeated/concurrent Stripe event | Race-condition test + webhook log | 0 orders |
| Access to a non-preview Lesson video without an Enrollment | Integration test calling the API and file URL directly | 0 successes |
| Webhook call with a missing or invalid `Stripe-Signature` | Integration test | 0 order status changes |
| Unpaid orders past their Stripe session expiry still in Pending/On hold status | DB query via the expiry job | 0 orders |
| Expired orders not handled by Admin still lingering after 1 hour | DB query | 0 orders |
| Payout vouchers exceeding the Instructor balance | Integration test | 0 vouchers created |
| Enrollments created from a payment event for Expired/Cancelled orders | Integration test | 0 Enrollments |
| Instructor share vs the ratio applied to the Paid order | Reconcile computation with orders | 100% match; old Paid orders unchanged when a ratio changes |
| Instructor balance vs total approved shares minus total payout vouchers | Ledger reconciliation | 100% match |
| Students with an Enrollment watching the latest approved version while a course awaits re-approval or is Rejected | Integration test | 100%; visitors seeing the course: 0 |
| Video upload that is not mp4 or exceeds 1 GB | Integration test | 100% rejected |
| Monthly uptime | Uptime monitoring | ≥ 99% |

## 7. Open Questions

No open questions. Answered 2026-11-25: OQ-01 (EUR), OQ-02 (Stripe session lifetime 30 minutes), OQ-03 (400 with `errorCode` and `errorMessage`), OQ-04 (seed Admin email).