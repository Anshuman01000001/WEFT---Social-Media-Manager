---
type: job
status: planned
tags:
  - job
aliases:
  - Minute cron
  - Scheduler
---
# Every-minute scheduler

Back to [[00 Home]] · Runs on the [[Cloud worker]] (cron `* * * * *`)

## Each minute
1. **Start due workflows**
   - Find `workflows` where `active` and `next_start_at <= now`.
   - Create a row in `runs` with `started_at = next_start_at` (the scheduled time, not the moment the job ran).
   - Send a "workflow started" email through the [[Email service]].
   - Work out the new `next_start_at` (see [[Time zones]]).
   - Close or keep the previous run, depending on the answer in [[Open questions]].
2. **Flag overdue steps**
   - For each active run, calculate deadlines with [[Status from timestamps]].
   - For each step that's newly overdue, send an email and record it in `notifications_sent`.
3. **Finish runs** where every step is completed.

## Must-haves
- **No duplicates**: the unique key on `notifications_sent` (see [[Data model#Tables]]) stops the same email going out twice if a run is retried.
- **Narrow queries**: only read due rows, which keeps D1 usage low. See [[Cloud database]].
- Emails can arrive up to about a minute late. That's acceptable.
