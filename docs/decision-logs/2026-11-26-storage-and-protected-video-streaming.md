---
date: 2026-11-26
status: Proposed
decided_on:
reconstructed: false
supersedes: []
superseded_by:
related: [FR-23, FR-34, FR-35, FR-46, NFR-08, NFR-20, NFR-21]
cards: []
---
# Storage and protected streaming for videos and thumbnails

## Context
Videos are kept as files in a static folder, encrypted by ffmpeg, and reachable only by Students with an Enrollment, the owning Instructor, Admin, or anyone for a Preview lesson (NFR-21). The product owner fixed the "static folder" and "ffmpeg" parts; how access is enforced was left to architecture. Thumbnails go straight to S3-compatible storage (FR-23).

## Options considered
- Serve the static folder directly from the web server: anyone with the URL can download. Rejected (violates NFR-21).
- Stream every byte through the API: simple, but bandwidth and CPU of one instance limit NFR-12 and NFR-20. Rejected.
- ffmpeg produces HLS with AES-128 encryption into a private Azure Blob container; the API checks Enrollment, ownership, Admin or Preview lesson, returns a playlist whose segment URLs are short-lived signed Blob URLs and serves the AES key after the same check: selected.

## Decision
Videos are encoded to encrypted HLS by a background job into a private Azure Blob container; the API authorizes access, serves the playlist with signed segment URLs and serves the AES key; thumbnails use signed (SAS) uploads to Blob Storage.

## Rationale
Two layers: the files are encrypted and access to them and to the key is authorized (NFR-21, NFR-08); segmenting and direct Blob delivery support a start within 3 seconds (NFR-20).

## Trade-offs / consequences
A signed segment URL can be shared until it expires, but the segments are encrypted and the key is authorized, and AES-128 is not DRM. Hosting moved from a VPS to Azure (see the Azure hosting log), which replaced the Nginx X-Accel-Redirect and MinIO design. Not yet confirmed by the product owner.

## Evidence
PRD FR-34, FR-35, NFR-21; docs/KaiEduMarket.md (Task 1.8 for presigned uploads).
