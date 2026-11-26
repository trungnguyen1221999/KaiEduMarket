# Domain Glossary — KaiEduMarket

The SINGLE place that fixes ONE name for each business concept, and the only mapping between display names (UI copy, documents) and names in code.

## Identity

| Display | Code | Definition | Do NOT call it | Related |
|---|---|---|---|---|
| Student | `Student` | Person who signs in with Google, buys and watches Courses. The account is created at first sign-in. | learner, user, customer, buyer | Visitor, Enrollment, Instructor |
| Instructor | `Instructor` | Student approved by an Admin who creates own Courses and Lessons and views own revenue and Revenue share. | teacher, lecturer, author, seller | Instructor profile, Instructor approval, Revenue share |
| Admin | `Admin` | Runs the whole system: approves, edits any Course, handles Orders, creates Payout vouchers. First account is created by seeding. | administrator, moderator, manager | Management app, Payout voucher |
| Visitor | `Guest` | Person not signed in; can view the Course list, Course detail and Preview lessons. | anonymous user, stranger | Student, Preview lesson |
| Sign in with Google | `SignInWithGoogle` | Sign-in action for Students and Instructors via Google SSO; no separate email verification. | Gmail login, register | Student, Instructor |

## Applications

| Display | Code | Definition | Do NOT call it | Related |
|---|---|---|---|---|
| Student web | `StudentWeb` | Public Next.js website (SEO) for Visitors and Students: browse, buy, learn. | student site, storefront, learner site | Student, Visitor |
| Management app | `AdminApp` | React app for Admins and Instructors to manage content, Orders and revenue. | admin panel, CMS, back office, dashboard | Admin, Instructor |

## Catalog

| Display | Code | Definition | Do NOT call it | Related |
|---|---|---|---|---|
| Course | `Course` | Sellable item with information, price and Lessons; belongs to one Instructor and one Category. | product, class, program | Lesson, Category, Instructor |
| Lesson | `Lesson` | Ordered unit of content in a Course holding one Video. | chapter, episode, unit | Course, Video, Preview lesson |
| Preview lesson | `PreviewLesson` | Lesson marked as watchable without buying, including by Visitors. | free lesson, sample, demo, trial | Lesson, Visitor |
| Video | `Video` | mp4 file (max 1 GB) of a Lesson, encrypted with ffmpeg, kept in a permission-protected static folder. | clip, media | Lesson, Video error report |
| Category | `Category` | Group managed by Admin that classifies Courses and filters the Course list. | topic, tag, genre | Course |
| Instructor profile | `InstructorProfile` | Instructor information shown on Courses; created when an Admin approves the Instructor. | profile, Instructor account | Instructor, Instructor approval |

## Course lifecycle

| Display | Code | Definition | Do NOT call it | Related |
|---|---|---|---|---|
| Unpublished | `Draft` | Course status when newly created or not yet submitted; not publicly visible. | draft (in UI), new | Pending approval |
| Pending approval | `PendingApproval` | Course status after submission, needs at least 1 Lesson; hidden from Visitors. Not the Order status Pending or a Pending share. | in review, submitted | Course approval, Pending share |
| Published | `Published` | Course status once an Admin approved it (or the Admin published it); visible in the public list. | live, public, approved (status) | Course approval |
| Rejected | `Rejected` | Course status after an Admin refused approval with a reason; the Instructor sees the reason and can resubmit. | declined, denied, returned | Rejection reason, Resubmit |
| Course approval | `CourseApproval` | Admin approves a pending Course so it is published, or rejects it with a required reason. | course review, publish | Pending approval, Rejected |
| Rejection reason | `RejectionReason` | Required text an Admin enters when rejecting a Course; the Instructor can read it. | review note, feedback | Rejected |
| Resubmit | `Resubmit` | Instructor sends a Rejected Course back to Pending approval. | submit again, republish | Rejected |
| Last approved version | `LastApprovedVersion` | Version of a Course last approved; Students with an Enrollment keep watching it while the Course awaits re-approval or is Rejected. | old version, public version | Enrollment, Pending approval |
| Instructor approval | `InstructorApproval` | Admin assigns the Instructor role to a registered user; the Instructor profile is created. | role upgrade, account upgrade | Instructor, Instructor profile |

## Ordering

| Display | Code | Definition | Do NOT call it | Related |
|---|---|---|---|---|
| Cart | `Cart` | List of Courses a Student intends to buy; one per Student; Checkout turns it into an Order. | basket | Order, Coupon |
| Coupon | `Coupon` | Discount code by percentage with an expiry and Course restriction; created by Admin only. | voucher, promo code, discount code | Cart |
| Final price | `FinalPrice` | Price after applying a Coupon, shown in the Cart and on the Order. | discounted price, total after discount | Cart, Coupon |
| Checkout | `Checkout` | Student turns the Cart into an Order, protected by an idempotency key. | place order, pay cart | Cart, Order |
| Order | `Order` | Record of buying one or more Courses by one Student, with status and total. | purchase, transaction, invoice | Checkout, Payment, Enrollment |
| Order item | `OrderItem` | One Course line in an Order with the price charged at Checkout. | line, purchase item | Order, Course |
| Order history | `OrderHistory` | List of a Student's own Orders with statuses; Admin sees all Orders in the Order list. | purchase history | Order |
| Pending | `Pending` | Order status: just created, not paid, until its Stripe Checkout Session expires. Not the Course status Pending approval. | New, unpaid, open | Expired, Paid |
| On hold | `OnHold` | Order status: amount or currency mismatch, or payment arrived after Expired/Cancelled; waits for an Admin. | abnormal, suspended | Amount discrepancy, Order resolution |
| Paid | `Paid` | Order status: payment received in full; triggers Enrollment and Revenue share. | Completed, fulfilled, successful | Enrollment, Revenue share |
| Cancelled | `Cancelled` | Order status: cancelled by an Admin or automatically 1 hour after Expired; revokes the Enrollment if any. | Canceled, void, refunded | Order resolution, Enrollment |
| Expired | `Expired` | Order status: unpaid when its Stripe Checkout Session expired; waits for an Admin, auto-Cancelled after 1 hour. | timed out, overdue | Cancelled, On hold |
| Order resolution | `OrderResolution` | Admin sets an Order in any status to Paid or Cancelled. | approve order, confirm order | Order, On hold |

## Enrollment

| Display | Code | Definition | Do NOT call it | Related |
|---|---|---|---|---|
| Enrollment | `Enrollment` | Right of one Student to watch one Course, created exactly once when an Order becomes Paid; each Course is bought once. | learning access, subscription, course registration, purchased course | Student, Course, Order |
| My courses | `MyCourses` | Page `/my-courses` listing the Courses a Student is enrolled in. | library, my learning | Enrollment, Student |

## Payment

| Display | Code | Definition | Do NOT call it | Related |
|---|---|---|---|---|
| Payment | `Payment` | Stripe payment of one Order, in EUR, test mode only. | transaction, charge | Order, Stripe Checkout Session |
| Stripe Checkout Session | `CheckoutSession` | Stripe-hosted payment page created for one Order; lasts 30 minutes. | payment link, payment page | Payment, Expired |
| Order reference | `OrderReference` | Identifier of an Order kept in the Stripe session metadata so the webhook can match the Order. | order code, payment code | Webhook, Order |
| Webhook | `StripeWebhook` | Stripe's call to the API reporting a payment; repeated deliveries mark an Order Paid only once. | hook, callback, IPN | Stripe-Signature, Amount discrepancy |
| Stripe-Signature | `Stripe-Signature` | Header Stripe sends with each webhook call; a missing or invalid one is rejected. | API key, secret key, token | Webhook |
| Amount discrepancy | `AmountDiscrepancy` | Difference between the amount or currency Stripe reports and the Order total, recorded when they mismatch. | wrong amount, price mismatch | On hold, Webhook |

## Revenue

| Display | Code | Definition | Do NOT call it | Related |
|---|---|---|---|---|
| Revenue | `Revenue` | Total of Paid Orders, viewed per Instructor and date range on the revenue dashboard. | income, sales | Revenue share |
| General ratio | `DefaultShareRate` | Default revenue-share ratio from system configuration, used for Instructors without a Custom ratio. | default ratio, general commission | Custom ratio |
| Custom ratio | `InstructorShareRate` | Ratio an Admin sets for one Instructor; applies only to Orders that become Paid after the change. | own ratio, individual commission | General ratio, Revenue share |
| Revenue share | `RevenueShare` | Instructor's part of the Revenue per Course in an Order; the ratio is copied into the Order when it becomes Paid. | commission, earnings, split | Order, Balance |
| Pending share | `PendingShare` | Status of a newly recorded Revenue share waiting for Admin approval. Not Pending approval. | pending commission | Revenue share, Balance |
| Balance | `Balance` | Approved Revenue shares minus Payout vouchers of one Instructor, kept inside the system. | Instructor account, wallet | Revenue share, Payout voucher |
| Payout voucher | `Payout` | Record an Admin creates (Instructor, amount, time, creator) for accounting to transfer money outside the system; never above the Balance. | voucher, payout request, withdrawal | Balance, Admin |

## Learning

| Display | Code | Definition | Do NOT call it | Related |
|---|---|---|---|---|
| Video processing status | `VideoProcessingStatus` | State of a Lesson video after upload: processing (ffmpeg in background), ready, or error with a message and a button to send a Video error report. | encode status, upload status | Video, Video error report |
| Video error report | `VideoErrorReport` | Report a Student sends to Admin when a Lesson video failed in ffmpeg processing. | bug report, feedback, complaint | Video, Lesson, Admin |

## Notifications

| Display | Code | Definition | Do NOT call it | Related |
|---|---|---|---|---|
| Welcome email | `WelcomeEmail` | Email sent via Resend once, right after a Student's first Google sign-in: confirms the account and links to `/courses`. | registration email, verification email | Student, Sign in with Google |
| Order paid email | `OrderPaidEmail` | Email sent via Resend when an Order becomes Paid: order code, Courses, total and a link to My courses. | order completion email, receipt | Paid, My courses |

## Screens and actions

| Display | Code | Definition | Do NOT call it | Related |
|---|---|---|---|---|
| Course list | `CourseList` | Student web screen `/courses`: Published Courses with Category filter, sorting and keyword search. | catalog, shop, home | Course, Category |
| Course detail | `CourseDetail` | Student web screen `/courses/[slug]`: Course information, price, Lessons, Instructor and the Add to cart or Start learning button. | product page | Course, Preview lesson |
| Learning page | `LearningPage` | Student web screen where a Student with an Enrollment watches the Lesson Videos of a Course. | player, classroom | Enrollment, Video |
| Payment result | `PaymentResult` | Student web page Stripe returns to; shows the Order status until it is Paid or failed. | thank-you page, callback page | Payment, Order |
| Order list | `OrderList` | Management app screen where an Admin sees all Orders with statuses. | transactions | Order, Order history |
| Revenue dashboard | `RevenueDashboard` | Management app screen with Revenue per Instructor and date range; an Instructor sees only their own. | report, analytics | Revenue, Balance |
| Add to cart | `AddToCart` | Button that adds a Course to the Cart. | buy now, add to basket | Cart |
| Start learning | `StartLearning` | Button that replaces Add to cart on a Course the Student already has an Enrollment for. | watch now, go to course | Enrollment, Course detail |
| Submit for approval | `SubmitForApproval` | Button that sends an Unpublished Course to Pending approval; Resubmit is only for Rejected Courses. | publish, request review | Pending approval, Resubmit |
| Send error report | `SendVideoErrorReport` | Button where a Student sends a Video error report. | report, complain | Video error report |
| Create payout voucher | `CreatePayout` | Button where an Admin creates a Payout voucher for an Instructor. | pay Instructor, withdraw | Payout voucher, Balance |
| Preview badge | `PreviewBadge` | Label shown on a Preview lesson. | free, demo | Preview lesson |
| Sign in with email | `SignInWithEmail` | Admin sign-in with email and password in the Management app. | admin login | Admin, Sign in with Google |
| Change password | `ChangePassword` | Admin action that changes their own password. | reset password, forgot password | Admin |
| Sign out | `SignOut` | Action that ends the session and revokes the user's tokens. | log out, exit | Sign in with Google |
| Order code | `OrderCode` | Identifier of an Order shown to Students, Admins and in the Order paid email. | order number, order id | Order, Order reference |
| Account menu | `AccountMenu` | Menu at the bottom of the Management app sidebar with Change password (Admin only) and Sign out. | user menu, profile menu | Change password, Sign out |