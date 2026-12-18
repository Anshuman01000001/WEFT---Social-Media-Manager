---
type: concept
status: draft
tags:
  - concept
aliases:
  - Schema
  - Tables
---
# Data model

Back to [[00 Home]] · Lives in [[Cloud database]] (and copied to the [[Desktop app]])

All times are stored in **UTC epoch milliseconds**. See [[Time zones]].

## Tables

### Workflows
`workflows`: id, name, category (e.g. `social`, `admin`), interval_value, interval_unit (`hours` | `days`), anchor_local_time, timezone, next_start_at, active, updated_at

### Steps
`steps`: id, workflow_id, position, name, est_minutes, updated_at

### Runs
`runs`: id, workflow_id, started_at, ended_at, status (`active` | `finished` | `abandoned`)
A run is one pass through a workflow's steps.

### Step completions
`step_completions`: run_id, step_id, completed_at

### Notifications sent
`notifications_sent`: run_id, step_id (null for "run started"), kind, sent_at. **Unique on (run_id, step_id, kind)**, which is how the [[Every-minute scheduler]] avoids duplicate emails.

### Social accounts
`social_accounts`: platform, account_id, access_token (encrypted), refresh_token (encrypted), expires_at. See [[Secrets and tokens]].

### Stats snapshots
`stats_snapshots`: id, platform, pulled_at, period_start, period_end, payload (JSON). The raw numbers that the [[Desktop app]] turns into a report. See [[Decision - Server collects, app calculates]].

## Not stored on purpose
Step deadlines and overdue flags are **calculated, not stored**. See [[Status from timestamps]].
