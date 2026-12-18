---
type: job
status: superseded
tags:
  - job
---
# Every-minute scheduler

**Renamed on 17 December 2026.** The job moved out of a cron trigger and into
the main process, and the cadence changed from 60 seconds to 30. It is now
[[Scheduler tick]].

The idea survived intact: state is derived from stored timestamps, so sleep,
wake, restart and crash all recover cleanly. See [[Status from timestamps]].
