---
type: job
status: deferred
tags:
  - job
aliases:
  - Weekly cron
  - Stats job
---
# Weekly stats pull

Back to [[00 Home]] · Deferred. Not built for the demo. It would run on the [[Cloud worker]], on a second cron trigger.

> **Deferred past the demo.** The API route needs a Business account plus Meta app review, and that does not clear before the 20th. See [[Scope for Dec 20]].

## Steps
1. For each connected account (the `social_accounts` table is Phase 2 - it is not built yet):
   - Refresh the token if needed: Instagram every week, Google on demand. See [[Secrets and tokens]].
   - Call [[YouTube API]] and [[Instagram API]] for the last 7 days.
   - Save the **raw response** as one row in `stats_snapshots`. See [[Data model#Tables]].
2. Email "Your weekly report is ready" through the [[Gmail SMTP]].

## What it doesn't do
No calculations or comparisons. The [[Desktop app]] does those the next time it opens. See [[Decision - Server collects, app calculates]].

## Limits
Cloudflare gives **50 subrequests per Worker invocation**, and Workers Free gives **10 ms CPU**. Both are tight for a large pull. With many posts, fetch account-level insights plus the top N posts, or spread the pull across several invocations.

## The fallback, if it is wanted later
Do not wait on the APIs. Tag workflows by channel, let him paste post URLs,
take the numbers by manual entry or CSV, and chart them inside the app from
the same SQLite file.

**The hard part is workflow-to-post attribution, not the API.** Any plan that
starts with "get the API approved" is starting at the wrong end.
