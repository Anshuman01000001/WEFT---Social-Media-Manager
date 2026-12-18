---
type: concept
status: active
tags:
  - concept
aliases:
  - Timezones
  - DST
---
# Time zones

Back to [[00 Home]]

The rule is simple because the locked cadence makes it simple.

## Rules
- Store every timestamp in **UTC epoch milliseconds**.
- The **UI** renders them in local time. That is the only place local time appears.
- **There is no per-workflow time zone.** `next_start_at` advances by a fixed number of minutes from the previous scheduled start, so the cadence never drifts and daylight saving cannot shift it.
- **Days and hours collapse into minutes** at the point the workflow is saved. `loop_interval_minutes` is the only interval the database stores.
- A "daily at 9am" rule is a **different rule type** and is deferred. Do not reintroduce per-workflow time zones to support it - that is a separate decision.

## The cloud runs on UTC
The Cloudflare Cron Trigger fires **on the minute, in UTC**. That has no effect on the cadence, because the cadence is a number of minutes, not a wall-clock time - but it does mean the tick's clock is UTC, and the worker must not "helpfully" convert anything to local time. See [[Scheduler tick]].

## Why
A fixed interval in minutes is immune to DST, immune to the client moving
between time zones, and immune to the clock being wrong for an hour twice a
year. The cost is that the start time drifts relative to the wall clock
across a DST boundary, which is the right trade for a loop that must keep
running.

Related: [[Data model]], [[Rules engine]], [[Status from timestamps]]
