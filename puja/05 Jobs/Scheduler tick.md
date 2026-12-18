---
type: job
status: planned
tags:
  - job
aliases:
  - Tick
  - Scheduler
  - Minute cron
---
# Scheduler tick

Back to [[00 Home]] · Runs in the [[Main process]]

A tick **every 30 seconds**, plus one **on app ready** and one **on power resume**.

There is no cron library and no cron string. Nothing is held in memory as a live timer: sleep, wake, restart and crash all recover from stored state. See [[Status from timestamps]].

## Each tick, inside a single SQLite transaction
1. **Open due runs.** For every active workflow whose `next_start_at` is in the past: open a run, or record a **missed cycle** if a run is still open; advance `next_start_at` past now; enqueue a start notification.
2. **Advance the steps.** For every open run: mark any uncompleted step past its deadline as overdue, activate the next step, enqueue an overdue notification.
3. **Flush the outbox.** Send pending notifications with retry and backoff. See [[Notification pipeline]].

## Must-haves
- **No duplicate runs.** The unique constraint on `runs (workflow_id, scheduled_start_at)` makes a repeated tick idempotent. See [[Data model]].
- **No duplicate notifications.** The unique `dedupe_key` on `notification_log` does the same for sends.
- **Missed cycles are visible, not silent.** If the machine was off, the cycle is recorded as missed with a notification, and the cadence continues unchanged. See [[Rules engine]].
- **Idempotency is a schema guarantee, not application logic.** The test asserts it. See [[Packaging and platforms]].

Related: [[Rules engine]], [[Notification pipeline]], [[Main process]]
