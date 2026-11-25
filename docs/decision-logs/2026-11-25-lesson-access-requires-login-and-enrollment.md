---
date: 2026-11-25
status: Active
decided_on:
reconstructed: false
supersedes: []
superseded_by:
related: [FR-16, FR-30, FR-46, NFR-08, NFR-21]
cards: []
---
# Lesson content requires login and enrollment

## Context
The product owner said students browse publicly but "if they want to access lesson they have to login". Two readings exist: login alone is enough, or login plus having bought (enrolled in) the course. Courses are sold, so the PRD had to pick one.

## Options considered
- Any logged-in student can open any lesson: makes payment pointless. Rejected.
- Logged-in and enrolled in the course, with preview Lessons open to everyone: follows KaiEduMarket.md (Enrollment = access after successful payment; Task 7.7 checks Enrollment in the API) and the reference PRD (FR-16, FR-46).

## Decision
Lesson content is returned only to a logged-in student who is enrolled in that course; the only exception is Lessons marked as preview.

## Rationale
Consistent with the selling model in the input, KaiEduMarket.md and the reference PRD. Enforced in the API, see NFR-08 and NFR-21.

## Trade-offs / consequences
Free courses (price 0) are not addressed in the PRD.

## Evidence
Product owner answer on authentication and reference PRD, 2026-11-25; docs/KaiEduMarket.md (Bounded contexts, Task 7.7).
