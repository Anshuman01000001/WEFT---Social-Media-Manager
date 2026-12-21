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

Back to [[00 Home]] · Runs in the [[Cloud worker]], on a Cloudflare Cron Trigger

A tick **every minute**, on the minute, in UTC. Cloudflare Cron Triggers cannot fire more often than once a minute, so this is the finest cadence available.

There is no cron library and no cron string. Nothing is held in memory as a live timer: a worker cold start, a deploy, or a crashed client all recover from stored state. See [[Status from timestamps]].

## Each tick, inside a single transaction
1. **Open due runs.** For every active workflow whose `next_start_at` is in the past: open a run; advance `next_start_at` past now; enqueue a start notification.
2. **Advance the steps.** For every open run: mark any uncompleted step past its deadline as overdue, activate the next step, enqueue an overdue notification. End any run whose last deadline has passed (`timed_out`, in-app notification only).
3. **Flush the outbox.** Send pending email notifications with retry and backoff, and leave the `os` and `in_app` rows for the app to pick up. See [[Notification pipeline]].

## Must-haves
- **No duplicate runs.** The unique constraint on `runs (workflow_id, scheduled_start_at)` makes a repeated tick idempotent. See [[Data model]].
- **No duplicate notifications.** The unique `dedupe_key` on `notification_log` does the same for sends.
- **Gui's comments:** no missed cycles. Runs end on their own at their last deadline, so a run is never still open when its workflow's next one starts (step 1 no longer records a missed cycle; step 2 now ends timed-out runs). See [[Rules engine]].
- **Idempotency is a schema guarantee, not application logic.** The test asserts it. See [[Packaging and platforms]].

## What the cloud buys
The tick runs whether or not the laptop is awake. A workflow starts on its schedule, the overdue email goes out on time, and the app shows the correct red chip when it is opened hours later. That is the reason for moving the schedule out of the app - see [[Decision - Cloud owns the schedule]].

## What it costs
- One minute, not thirty seconds. Cloudflare cron fires on whole minutes.
- **Cron changes take up to 15 minutes to propagate**, so a schedule edit is not instant.
- The tick spends a little of the Cloudflare budget every minute, whether or not anything is due.

Related: [[Rules engine]], [[Notification pipeline]], [[Cloud worker]], [[Gmail SMTP]]
