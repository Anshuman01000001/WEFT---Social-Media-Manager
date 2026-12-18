---
type: component
status: planned
tags:
  - component
aliases:
  - Cloudflare Worker
  - Server
  - Backend
---
# Cloud worker

Back to [[Architecture overview]]

A Cloudflare Worker written in TypeScript. It's small (a few hundred lines) and always on, and you never manage a server.

## Three jobs in one Worker
1. **HTTP API** for the [[Desktop app]]
   - `GET/POST/PUT/DELETE /workflows`, `/steps`
   - `POST /runs/:id/steps/:stepId/complete`
   - `GET /state`: everything the app needs to draw countdowns
   - `GET /stats?since=`: raw social snapshots
   - `GET /connect/youtube`, `/connect/instagram` and their `/callback` routes for OAuth
2. **Cron trigger, every minute** → [[Every-minute scheduler]]
3. **Cron trigger, weekly** (trigger app's processing for weekly report)→ [[Weekly stats pull]]

Two cron triggers fit within the free plan's limit of 5 per account.

## Free-plan limits that matter
- 100,000 requests a day: the app plus the minute cron uses a tiny fraction of this.
- **10 ms CPU per run**: time spent waiting on the network doesn't count, so API calls are fine. Avoid heavy number-crunching here; that belongs in the [[Desktop app]].
- **50 outgoing requests per run**: this matters for the [[Weekly stats pull]] if there are many posts. Paginate, or split the pull across several runs.

## Security
- One shared API key, stored as a Worker secret and in the app. See [[Secrets and tokens]].
- Optional: a tiny router such as Hono to keep the routes tidy

Data lives in the [[Cloud database]]. Emails go out through the [[Email service]].
