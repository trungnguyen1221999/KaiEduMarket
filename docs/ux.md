# UX — KaiEduMarket

Sources: [prd.md](prd.md) (personas, FR), [domain-glossary.md](domain-glossary.md) (every label, screen name and state name comes from the Display column), [architecture.md](architecture.md) section 2 (Next.js 16 + React Vite). No brand guideline exists, so visual values and defaults below are [PROPOSED - NEEDS REVIEW] until the product owner confirms them. UI base: Tailwind + shadcn/ui shared through `packages/ui` ([log](decision-logs/2026-11-26-tailwind-and-shadcn-ui-for-both-frontends.md)).

## 1. Design principles

| # | Principle | Tied to persona | Consequence for the UI |
|---|---|---|---|
| 1 | Few steps to buy, sign in only when needed | Student has basic computer skills; Visitor sees everything public (FR-02, FR-46) | Browse, search and Preview lessons need no sign-in. Sign in with Google appears at Add to cart. From the Cart to the Stripe page is at most 3 screens, and Payment result shows only the status |
| 2 | No technical words | Student and Instructor are not developers (NFR-23) | Never show ffmpeg, webhook, token, idempotency, HTTP codes or `errorCode`. Errors say what happened and what to do next |
| 3 | Every asynchronous state is visible with the next step | Courses in Pending approval, Orders On hold, Videos in Processing wait on a person or a job | Status badge plus one sentence: what you must do, or who you are waiting for. Users never guess |
| 4 | Instructor follows a sequence and the system blocks mistakes early | Instructor is trained outside programming and works unaided (NFR-23) | Create a Course in steps (information → Lessons → Submit for approval); checklist "at least 1 Lesson" before Submit for approval; wrong file types rejected when chosen |
| 5 | Admin gets dense information, heavy actions confirm the consequence | Admin is an expert handling many Orders and Courses (FR-24, FR-33) | Tables with filter and search; Cancelled, Rejected and Create payout voucher always go through a modal stating the exact effect |

## 2. Information Architecture

### Student web (Visitor and Student)

```
Header: logo · search box · Cart (course count) · My courses · account menu (Order history, Sign out) / Sign in with Google
├─ Course list  /courses ........................ FR-01, FR-44
├─ Course detail  /courses/[slug] ............... FR-02, FR-06, FR-30
│   └─ Preview lesson (plays in place, Visitors too) ... FR-45, FR-46
├─ Sign in with Google (SSO redirect) ........... FR-03, FR-27
├─ Cart + Coupon  /cart ......................... FR-06, FR-07, FR-29   (sign-in needed)
├─ Payment (Stripe page) → Payment result  /payment/result ... FR-08–FR-11, FR-32   (sign-in needed)
├─ My courses  /my-courses ...................... FR-15              (sign-in needed)
│   └─ Learning page (Video + Lesson list) ...... FR-16, FR-34, FR-50
└─ Order history  /orders ....................... FR-37              (sign-in needed)
```

A signed-out person opening a page that needs sign-in is sent to Sign in with Google and returned to that page (FR-03). `/` shows the Course list.

### Management app (Admin and Instructor)

Left sidebar; items depend on the role (the API still checks permissions, FR-05).

| Sidebar item | Roles | Screens | FR |
|---|---|---|---|
| Revenue dashboard | Admin, Instructor | Revenue per Instructor and date range; an Instructor sees only their own with Revenue share and Balance | FR-25 |
| Courses | Admin, Instructor (own) | List; Course editor (information, price, thumbnail); Lessons (add, edit, delete, reorder, Video upload, Preview badge); Submit for approval; Resubmit | FR-19–FR-23, FR-35, FR-45, FR-21, FR-51 |
| Instructor profile | Instructor (own) | Edit profile | FR-43 |
| Course approval | Admin | Queue of Pending approval Courses; approve or reject with Rejection reason | FR-36, FR-49 |
| Orders | Admin | Order list, Order detail, Order resolution | FR-24, FR-33 |
| Instructor approval | Admin | Registered users, approve as Instructor (confirm modal); Instructors list, edit or delete Instructor profile, set or clear Custom ratio | FR-40, FR-18, FR-39 |
| Pending share | Admin | Approve Revenue shares | FR-47 |
| Payout voucher | Admin | List; Create payout voucher | FR-48 |
| Category | Admin | CRUD | FR-17 |
| Coupon | Admin | CRUD | FR-31 |
| Video error report | Admin | List with the related Lesson | FR-50 |
| Account menu | Both | Sign out; Change password (Admin only) | FR-04, FR-42 |

## 3. Main flows

Every flow has four required states: **Loading / Empty / Error / Success**. Message wording follows section 7.

### Flow: Browse and view a Course (Visitor, Student)
1. Open the Course list; filter by Category, sort by price or date, or type a keyword (diacritics optional, FR-44); paginated.
2. Choose a Course; Course detail shows price, Instructor and the Lesson list (Preview badge on Preview lessons).
3. Main button by state: not owned → Add to cart; already has an Enrollment → Start learning (FR-30); a Visitor pressing Add to cart → Sign in with Google.
- **Loading:** card grid skeleton (list), info block skeleton (detail).
- **Empty:** no Courses → "There are no Courses yet"; search or filter finds nothing → "No matching Courses" with a "Clear filters" button.
- **Error:** load failure → in-page error block with "Try again"; unknown slug or a Course that is not Published → not-found page with a button to the Course list.
- **Success:** Add to cart → toast "Added to your cart" with a "View cart" link; the header count updates.

### Flow: Sign in with Google (Student, Instructor)
1. Press Sign in with Google, choose the account, return to the page being viewed.
2. First time: a Student account is created and the Welcome email is sent in the background (FR-27), never blocking the UI.
- **Loading:** full-page "Signing you in…" on return.
- **Empty:** not applicable.
- **Error:** cancelled or Google failure → back to the previous page with a banner "Sign-in was not completed. Please try again." and the Sign in with Google button.
- **Success:** the header shows the account; no toast except the first time ("Welcome to KaiEduMarket").

### Flow: Cart and Coupon (Student)
1. The Cart lists Courses with prices; remove any Course (FR-29).
2. Enter a Coupon and Apply; the discount and Final price appear (FR-07).
3. Press Checkout (next flow).
- **Loading:** skeleton rows; Apply shows a spinner, other buttons stay usable.
- **Empty:** "Your cart is empty" with a "Browse Courses" button.
- **Error:** expired or inapplicable Coupon → message under the field with the reason ("This Coupon has expired", "This Coupon does not apply to the Courses in your cart"), cart unchanged; an already-owned Course (FR-30) → "You already own this Course" with a Start learning link.
- **Success:** applied Coupon → discount line in Success color and a "Remove Coupon" button; removing a Course recalculates the Final price at once.

### Flow: Checkout and Payment (Student)
1. Checkout creates a Pending Order (pressing twice still gives one Order, FR-09) and sends the Student to the Stripe page.
2. After paying, Stripe returns to Payment result, which asks for the Order status every ~3 seconds (FR-11) and shows the Order code.
3. When the Order is Paid, a link to My courses appears.
- **Loading:** Checkout button has a spinner and is disabled until the result; Payment result shows a status skeleton.
- **Empty:** opening Payment result without an Order → redirect to the Cart.
- **Error:** (a) creating the Order or the Stripe page fails → banner in the Cart, cart unchanged, "Try again" button; (b) status request fails → keep the last status and show a small strip "Could not refresh the status, trying again"; (c) over the rate limit (429) → "You are going a little fast. Please try again in a few minutes."
- **Success and other statuses:**
  - Paid: title "Payment successful", Order summary; the link to My courses reads "Unlocking your Course…" until the Enrollment exists (up to ~30 s, NFR-02) and never shows an error while waiting.
  - Expired: "This Order has Expired" with a "Back to cart" button, plus "If you already paid, the Order moves to On hold for an Admin to review" (FR-53).
  - On hold: "We received your payment but an Admin needs to check it. You do not need to do anything" (FR-13).

### Flow: Learn (Student, Visitor on Preview lessons)
1. My courses → choose a Course → Learning page: Video left/top, Lesson list right/below. A Visitor opens a Preview lesson from Course detail.
2. A Student keeps learning when the Course is hidden or under re-approval; no banner mentions it (FR-16, FR-49).
- **Loading:** 16:9 Video frame skeleton; the Video starts within 3 s (NFR-20), after that a spinner on the frame.
- **Empty:** My courses without Courses → "You do not have any Courses yet" with "Browse Courses".
- **Error:** Video Processing → "This video is still being prepared. Please come back later."; Video Error → "This video has a problem" with Send error report (FR-35, FR-50); no Enrollment on a direct URL → Course detail with "Buy this Course to watch this Lesson"; a non-Preview lesson for a Visitor → Sign in with Google.
- **Success:** after Send error report → toast "Your report was sent to the Admin" and the button becomes a disabled "Report sent".

### Flow: Instructor creates and submits a Course
1. Courses → Create: information, price, Category, thumbnail → Save (status Unpublished, FR-19, FR-23).
2. Add Lessons: title, choose a Video (mp4 up to 1 GB), optional Preview badge, drag to reorder (FR-20, FR-35, FR-45).
3. Submit for approval: checklist (at least 1 Lesson, information complete) → Pending approval (FR-21).
4. Rejected: a top banner shows the Rejection reason and a Resubmit button (FR-49, FR-51). Editing a Published Course first opens a modal: "The Course will be hidden from Visitors until an Admin approves; Students who already bought it keep the last approved version" (FR-22).
- **Loading:** form skeleton; Save spinner; Video upload shows a % progress bar and a Cancel button, then the Video shows Processing.
- **Empty:** no Courses → "You do not have any Courses yet" with "Create Course"; a Course without Lessons → "No Lessons yet" with an add button, and Submit for approval disabled with the reason.
- **Error:** non-mp4 or over 1 GB → reported at file selection, before upload; interrupted upload → "The upload was interrupted" with "Upload again"; Video Error → Error badge on the Lesson; field errors under the right field (FR-26).
- **Success:** Save → toast "Saved"; Submit for approval → Pending approval badge and "An Admin will review this Course. You do not need to do anything else".

### Flow: Admin and Instructor sign in, Admin changes password
1. Opening the Management app signed out shows `/sign-in` with two buttons: Sign in with Google (Instructor) and Sign in with email (Admin). Sign in with email goes to the sign-in page of the authorization server (Email, Password, Sign in) and returns to the page that was opened (FR-04). A Student account without Instructor or Admin role sees a "no permission" state with Sign out.
2. Account menu → Change password (Admin only): Current password, New password → Save (FR-42); the next sign-in uses the new password.
3. Account menu → Sign out ends the session and revokes tokens.
- **Loading:** Sign in and Save buttons show a spinner while sending.
- **Empty:** not applicable.
- **Error:** cancelled or failed Google sign-in → back to `/sign-in` with "Sign-in was not completed. Please try again."; wrong credentials → block at the top "Email or password is incorrect." (never says which); Change password errors per field (FR-26), for example "Current password is incorrect".
- **Success:** sign-in → Management app; Change password → toast "Password changed".

### Flow: Admin Course approval
1. Course approval → open a Pending approval Course, review information and Lessons.
2. Approve → the Course is Published. Reject → modal with a required Rejection reason (FR-36, FR-49). A Course published by an Admin skips this step.
- **Loading:** table skeleton; Approve and Reject buttons spin.
- **Empty:** "Nothing is waiting for approval".
- **Error:** empty Rejection reason → error under the field, modal stays open; Course already handled by another Admin → error toast and the row refreshes.
- **Success:** toast "Course approved" or "Course rejected"; the row leaves the queue.

### Flow: Admin handles an Order
1. Orders → filter by status; On hold and Expired first. Order detail shows Order code, Student, Courses and any Amount discrepancy.
2. Choose "Set to Paid" or "Set to Cancelled" → modal states the effect (Paid creates the Enrollment and Revenue share; Cancelled removes the Enrollment if one exists) → confirm (FR-33).
- **Loading:** table skeleton; Confirm spins.
- **Empty:** "No Orders yet" / "No Orders have this status".
- **Error:** the Order changed meanwhile (webhook or another Admin) → toast "This Order was just updated. Please review it again." and the detail reloads.
- **Success:** toast "Order is now Paid" or "Order is now Cancelled"; badge and status history update.

### Flow: Admin approves Pending shares and creates a Payout voucher
1. Pending share → Approve → the amount is added to the Instructor's Balance (FR-47).
2. Payout voucher → Create payout voucher: choose Instructor (their Balance is shown), enter an amount, confirm; a fixed note says "Accounting transfers the money outside the system" (FR-48).
- **Loading:** table skeleton; buttons spin.
- **Empty:** "No Pending shares" / "No Payout vouchers yet".
- **Error:** amount above the Balance → under the field "The amount is higher than the Balance (€1,200.00)", submit blocked.
- **Success:** toast "Pending share approved" / "Payout voucher created"; the Balance updates in place.

## 4. Design tokens [PROPOSED - NEEDS REVIEW]

Clean neutral baseline with one blue accent (fits learning content). Sizes and contrast are chosen so basic-skill users read easily. Values follow the Tailwind palette; re-check contrast at implementation.

| Token | Value | Tint background | Used for |
|---|---|---|---|
| `primary` | `#2563EB` | `#DBEAFE` | Main buttons, links, focus ring, Pending (Order) badge |
| `secondary` | `#475569` | `#F1F5F9` | Secondary buttons, muted text, Unpublished and Cancelled badges |
| `success` | `#15803D` | `#DCFCE7` | Paid, Published, Ready, success toast |
| `warning` | `#B45309` | `#FEF3C7` | Pending approval, On hold, Processing, Pending share |
| `error` | `#B91C1C` | `#FEE2E2` | Errors, Rejected, Expired, danger buttons |
| `text` / `text-muted` | `#0F172A` / `#475569` | none | Main text / secondary text (text on a tint uses the dark color of its own token) |
| `border` / `bg` | `#CBD5E1` / `#F8FAFC` (cards `#FFFFFF`) | none | Borders, page background |

| Typography | Size / line height (px) | Used for |
|---|---|---|
| Font | Inter, latin subset, self-hosted through `next/font` and the Vite build | Both apps |
| `xs` | 12 / 16 | Captions, badges |
| `sm` | 14 / 20 | Base size in the Management app; secondary text in Student web |
| `base` | 16 / 24 | Base size in Student web and inputs (at least 16 so iOS does not zoom) |
| `lg` / `xl` | 18 / 28 · 20 / 28 | Card titles, section titles |
| `2xl` / `3xl` | 24 / 32 · 30 / 36 | Page titles; Course detail title from `md` up |

| Spacing and shape | Values |
|---|---|
| Spacing (4 px base) | `1`=4 · `2`=8 · `3`=12 · `4`=16 · `6`=24 · `8`=32 · `12`=48 · `16`=64. Inside a card `4`, between cards `6`, between large sections `12` |
| Radius | 8 px (buttons, inputs, cards), 12 px (modals) |
| Breakpoints | `sm` 640 · `md` 768 · `lg` 1024 · `xl` 1280 (Tailwind defaults); container at most 1280 |

Display formats: money `€1,200.00` (EUR only); date `dd/MM/yyyy HH:mm` in the user's local time.

## 5. Component patterns

| Component | Default behavior | When to use which |
|---|---|---|
| Form | Label above the input; required fields marked "(required)" in words; validate on blur and on submit; error under the field in `error` with an icon; server 400 errors (FR-26) attach to the right field; the submit button is disabled only while sending (with a spinner), not just because the form is invalid; scroll and focus to the first error; warn when leaving unsaved changes | One column. Long forms (Course) are grouped with headings and a sticky Save. Money inputs accept digits only |
| Table (Management app) | First column is the identifier; sortable columns; search and filters above; 20 rows per page; status as Badge; row actions in the last column (at most 2 buttons, the rest in a "…" menu); clicking a row opens the detail | Data with 3 or more columns to compare or filter. Student-facing Course lists use a card grid, not a table. Order history is a table from `md` up and stacked cards below |
| Modal | Title is the action as a question ("Cancel this Order?"); body states the concrete effect; confirm button named with a verb ("Cancel Order", "Reject Course"), the other "Go back"; Esc and backdrop close it unless sending; never nested | Only to confirm hard-to-undo actions (Cancelled, Rejected, Create payout voucher, editing a Published Course) or to collect one required field (Rejection reason). Danger actions use `error`. Never for success messages |
| Toast | Bottom right (mobile: top), 4 s, at most 3 stacked; errors stay until closed | Success and errors that belong to no field. Field errors go under the field. Important results (Paid, payment errors) use an in-page block, not a toast |
| Empty state | Icon, one sentence with the reason, at most one action button | Three kinds: no data yet (create or browse button), filter or search found nothing ("Clear filters"), no permission (back button) |
| Skeleton | Same layout as the real content, soft pulse (off when the user prefers reduced motion); shown only if loading takes over 300 ms | Page, list, card and detail loads. Spinners only inside buttons and the Video frame. Uploads use a progress bar with % |
| Status badge | Always text, never color only, exact glossary names | Pending `primary` · On hold `warning` · Paid `success` · Cancelled `secondary` · Expired `error` · Unpublished `secondary` · Pending approval `warning` · Published `success` · Rejected `error` · Video: Processing `warning` (small spinner), Ready `success`, Error `error` · Pending share `warning` |
| In-page banner | Horizontal block at the top of the content, with icon, never auto-dismissed | States that need attention for a while: Rejection reason, status refresh failing, On hold |

## 6. Minimum accessibility

- **Contrast:** text at least 4.5:1 against its background; icons and input borders at least 3:1. Use only section 4 tokens. Status is never conveyed by color alone.
- **Keyboard:** every button, link, input and Course card works with Tab, Enter and Space; a 2 px `primary` focus ring is never removed. Modals trap focus, close with Esc and return focus to the opener. The Video player is keyboard controllable.
- **Labels:** every input has a visible `<label>` (a placeholder is never the label); errors are tied to the field with `aria-describedby`; toasts and error banners use `aria-live`.
- **Alt text:** Course thumbnail alt is the Course title; decorative images use `alt=""`; icon-only buttons have an `aria-label`.
- **Touch targets:** at least 44×44 px on Student web mobile.

## 7. Tone of voice [PROPOSED - NEEDS REVIEW]

| Aspect | Convention |
|---|---|
| Language | English, matching the glossary Display column; multi-language is out of the MVP scope and no UI language has been confirmed |
| Form of address | Student web and Instructor guidance: "you", the system says "we" only when needed, subject often dropped. Management app: neutral and short, no pronouns ("Saved", "The Order cannot be cancelled") |
| Formality | Polite and friendly, short sentences; no slang, no stacked exclamation marks, no all-caps sentences |
| Terms | Only glossary Display names (Student, Order, My courses; never "learner", "purchase", "bought course"). No technical terms for Students and Instructors |
| Button labels | Verb + object, 1 to 3 words: "Add to cart", "Submit for approval", "Create payout voucher"; never a bare "OK", "Submit" or "Confirm" |

**Error messages:** what happened + what to do next; never blame the user; no HTTP codes or `errorCode`. Errors the user cannot fix add a small line "Reference: {CorrelationId}" for support (NFR-15).

| Situation | Do | Do not |
|---|---|---|
| Coupon expired | "This Coupon has expired. Try another one." | "Error 400: coupon invalid" |
| Network or server error | "Something went wrong while loading. Please try again in a few minutes." | "Internal Server Error" |
| Wrong file type | "Only mp4 videos up to 1 GB are accepted." | "Invalid file type" |
| Video Error | "This video has a problem. You can Send error report so an Admin can check it." | "ffmpeg exited with code 1" |
| No Lesson on submit | "A Course needs at least 1 Lesson before you can Submit for approval." | "Validation failed" |

**System messages** (toasts, banners, emails FR-14 and FR-27): short past tense for results ("Saved", "Added to your cart"); present tense for progress ("Processing video…"). Emails: the subject names what happened plus the Order code when there is one, same "you" voice, one action link (My courses or Course list).

## 8. Responsive [PROPOSED - NEEDS REVIEW]

| Breakpoint | Student web (mobile-first, NFR-03) | Management app (desktop-first) |
|---|---|---|
| Below 640 | 1 column; collapsed menu (hamburger); 1-column Course cards; Course detail has a sticky bottom bar with price and Add to cart / Start learning; Learning page has a full-width 16:9 Video with the Lesson list below | Message "Please use a computer or tablet for management" with a Sign out button |
| `sm` 640 – `md` 768 | 2-column Course cards; Order history as cards | Not supported below 768 |
| `md` 768 – `lg` 1024 | 3-column cards; Order history as a table; Course detail in 2 columns | Icon sidebar that expands on click; tables scroll horizontally; 1-column forms |
| `lg` 1024 and above | 4-column cards; Course detail in 2 columns with a sticky buy card; Learning page with Video left and Lesson list right | Fixed expanded sidebar; full tables; 2-column Course form (information + thumbnail) |

Thumbnails use `next/image` at a fixed 16:9 ratio so the layout does not shift (NFR-03). There is no separate mobile app (out of scope).
