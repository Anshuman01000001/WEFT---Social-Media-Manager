---
type: component
status: planned
tags:
  - component
aliases:
  - Cloudflare Worker
  - Server
  - Backend
  - Worker
---
# Cloud worker

Back to [[Architecture overview]]

A Cloudflare Worker written in TypeScript. It is small, it is always on, and you never manage a server. It owns everything that has to happen even when the client's laptop is closed.

## Three jobs in one Worker
1. **HTTP API** for the [[Desktop app]] - the only way the app changes anything
   - `POST/PUT/DELETE /workflows`, `/steps`
   - `POST /workflows/:id/active`, `POST /step-runs/:id/complete`
   - `GET /state` - everything the app needs to draw the screen
   - `PUT /settings`, `POST /test-email`, `GET /export`
2. **Cron Trigger, every minute** -> [[Scheduler tick]]
3. **The email flush** - sends the pending rows in `notification_log`

## It runs the engine
The Worker imports the same pure engine the app uses. The Worker is the only writer: it opens runs, writes `due_at`, activates steps and computes the early reward. The app renders what the Worker decided and never decides for itself. See [[Rules engine]].

## Free-plan limits that matter
- **10 ms CPU per invocation** on Workers Free. That is enough for the tick, but not comfortably enough for a TLS SMTP handshake. **Use Workers Paid ($5/month)** so the email flush has room.
- **100,000 requests a day**: the app plus the minute cron uses a tiny fraction of this.
- **5 Cron Triggers per account.** We need exactly one.
- 50 subrequests per invocation.
- **Cron Trigger changes take up to 15 minutes to propagate**, so editing a schedule does not take effect instantly. Worth remembering before demonstrating a change live.

## Security
- One shared API key, stored as a Worker secret and in the app's safeStorage. Every request carries it. See [[Secrets and tokens]].
- The Gmail credentials are Worker secrets too. See [[Gmail SMTP]].

Data lives in the [[Cloud database]]. Emails go out through [[Gmail SMTP]].
