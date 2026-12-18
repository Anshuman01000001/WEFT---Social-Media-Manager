---
type: job
status: superseded
tags:
  - job
---
# Every-minute scheduler

**Superseded on 17 December 2026**, and moved to the cloud on 18 December 2026. The job now runs on a Cloudflare Cron Trigger, every minute, inside the [[Cloud worker]].

See [[Scheduler tick]] for what it actually does.

The idea survived both moves intact: state is derived from stored timestamps, so sleep, wake, restart, a worker cold start and a crash all recover cleanly. See [[Status from timestamps]].
