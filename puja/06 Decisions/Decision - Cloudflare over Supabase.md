---
type: decision
status: accepted
date: 2026-12-17
tags:
  - decision
---
# Decision - Cloudflare over Supabase

Back to [[00 Home]] · Affects [[Cloud worker]], [[Cloud database]], [[Scheduler tick]], [[Gmail SMTP]]

> **Superseded on 17 December 2026, then restored on 18 December 2026.** The original premise - that emails and schedules must work while the client's computer is off - turned out to be the deciding factor after all. This decision now stands as written. See [[Decision - Cloud owns the schedule]].

## Context
Emails and schedules must work while the client's computer is off, at no cost and with as little setup as possible.

## Decision
**Cloudflare Workers + D1 + Cron Triggers**, with **SMTP** for email.

## Why
- The free plan includes cron triggers, so no separate scheduler service is needed.
- Free projects don't pause when inactive. Free Supabase projects can pause, which is risky for something that has to fire on time.
- D1 is SQLite, the same shape as the app's local cache.
- Five cron triggers per account is far more than the one we need, and the free tier's 500 MB database and 100,000 requests a day are orders of magnitude more than one user needs.

## Trade-offs
- Free-plan limits on CPU per run, outgoing requests and daily D1 reads and writes. Fine at this scale; see [[Cloud worker]].
- **Workers Free gives 10 ms CPU**, which is thin for the email flush. Use Workers Paid. See [[Risks]].
- **Cron changes take up to 15 minutes to propagate.**
- No built-in user accounts. Not needed for one user.

## Alternatives considered
- Supabase (Edge Functions + pg_cron): familiar, but free projects can pause.
- A small VPS: more control, but it costs money and needs looking after.
