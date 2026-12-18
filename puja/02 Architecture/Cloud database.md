---
type: component
status: superseded
tags:
  - component
---
# Cloud database

**Superseded on 17 December 2026.** There is no hosted database any more. The
data lives in one local SQLite file, in the app's user-data directory.

- The tables, as they now exist: [[Data model]]
- The code that opens the file: [[Main process]]
- Why the cloud was dropped: [[Decision - Local first, no cloud]]

This note is kept as a pointer. The D1 free-tier limits - read and write caps,
Time Travel, the 500 MB ceiling - no longer apply, because there is no D1.
