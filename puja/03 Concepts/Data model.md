---
type: concept
status: active
tags:
  - concept
aliases:
  - Schema
  - Tables
---
# Data model

Back to [[00 Home]] · Lives in the [[Cloud database]] (D1). The app keeps only a disposable cache of it - see [[Sync between app and cloud]].

All timestamps are **UTC epoch milliseconds**. The UI renders them in local time. See [[Time zones]].

## Tables

### workflows
`id, name, color, icon, loop_interval_minutes, next_start_at, is_active, created_at, updated_at`

Days and hours collapse into minutes. The total estimated time is computed from the steps and is **never stored**.

### steps
`id, workflow_id, position, title, estimate_minutes`

Unique on `(workflow_id, position)`.

### runs
`id, workflow_id, scheduled_start_at, started_at, ended_at, status`

Unique on `(workflow_id, scheduled_start_at)`. **This constraint is what makes automatic starting idempotent**: a repeated tick cannot create a second run.

**Gui's comments:** `status` is `running`, `completed` (every step done = pass) or `timed_out` (ended on its own at the last deadline = fail). History and Usage (Jira KAN-43, KAN-44) reads these values. `step_runs.status` is `pending`, `active`, `overdue` or `completed`. `workflows` also gets an optional `category` (Jira KAN-31).

### step_runs
`id, run_id, step_id, position, due_at, activated_at, completed_at, status, early_minutes`

`due_at` is written once, at run start, and **never moves**. See [[Status from timestamps]].

### notification_log
`id, dedupe_key (unique), type, channel, run_id, step_run_id, status, attempts, sent_at, error`

Doubles as the email outbox and as the in-app notification centre. See [[Notification pipeline]].

- `channel` is `email`, `os` or `in_app`.
- `status` is `pending`, `sent`, `delivered` or `failed`. The worker sends the `email` rows; the app delivers the `os` rows and marks them `delivered`.

### settings
`key, value`

Recipient address, reward threshold, demo time scale, launch-at-login flag, and the API key hint.

## Not stored on purpose
- The workflow's total estimated time - it is computed from the steps.
- Any deadline other than `step_runs.due_at`. Once written, it is fixed. See [[Rules engine]].
- Social media accounts and stats snapshots. Those are deferred past the demo. See [[Weekly stats pull]].
