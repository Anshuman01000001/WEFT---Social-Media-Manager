---
type: component
status: superseded
tags:
  - component
---
# Cloud worker

**Superseded on 17 December 2026.** There is no cloud worker any more - the
schedule, the database and the email sender all live in the local Electron app.

- The tick loop that replaces the cron trigger: [[Scheduler tick]]
- The tier that replaces the Worker: [[Main process]]
- Why the cloud was dropped: [[Decision - Local first, no cloud]]

This note is kept as a pointer. The old design - cron triggers, free-plan CPU
limits, OAuth callbacks on a fixed URL - is no longer how the app works.
