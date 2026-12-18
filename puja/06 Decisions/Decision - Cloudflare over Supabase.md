---
type: decision
status: accepted
date: 2026-12-17
tags:
  - decision
---
# Decision - Cloudflare over Supabase

Back to [[00 Home]] · Affects [[Cloud worker]], [[Cloud database]]

## Context
Emails and schedules must work while the client's computer is off, at no cost and with as little setup as possible.

## Decision
**Cloudflare Workers + D1 + Cron Triggers**, with **SMTP** for email.

## Why
- The free plan includes cron triggers, so no separate scheduler service is needed.
- Free projects don't pause when inactive. Free Supabase projects can pause, which is risky for something that has to fire on time.
- D1 is SQLite, the same as the app's local copy.

## Trade-offs
- Free-plan limits on CPU per run, outgoing requests and daily D1 reads and writes. Fine at this scale; see [[Cloud worker]].
- No built-in user accounts. Not needed for one user.

## Alternatives considered
- Supabase (Edge Functions + pg_cron): familiar, but free projects can pause.
- A small VPS: more control, but it costs money and needs looking after.
