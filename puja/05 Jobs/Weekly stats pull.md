---
type: job
status: phase-2
tags:
  - job
aliases:
  - Weekly cron
  - Stats job
---
# Weekly stats pull

Back to [[00 Home]] · Runs on the [[Cloud worker]] (cron e.g. `0 6 * * 1`, Mondays 06:00 UTC)

## Steps
1. For each connected account in `social_accounts`:
   - Refresh the token if needed: Instagram every week, Google on demand. See [[Secrets and tokens]].
   - Call [[YouTube API]] and [[Instagram API]] for the last 7 days.
   - Save the **raw response** as one row in `stats_snapshots`. See [[Data model#Tables]].
2. Email "Your weekly report is ready" through the [[Email service]].

## What it doesn't do
No calculations or comparisons. The [[Desktop app]] does those the next time it opens. See [[Decision - Server collects, app calculates]].

## Limits
The free plan allows 50 outgoing requests per run. With many posts, fetch account-level insights plus the top N posts, or spread the pull across a few runs. See [[Cloud worker]].
