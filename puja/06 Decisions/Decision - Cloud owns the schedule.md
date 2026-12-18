---
type: decision
status: accepted
date: 2026-12-18
tags:
  - decision
---
# Decision - Cloud owns the schedule

Back to [[00 Home]] · Affects [[Scheduler tick]], [[Cloud worker]], [[Cloud database]], [[Sync between app and cloud]], [[Decision - Local first, no cloud]]

## Context
Requirement #1 is that workflows start automatically on their schedule. A local scheduler can only honour that while the machine is awake and the app is alive. On 17 December we accepted that gap and called it "missed cycles" - a visible miss instead of silent drift.

The client is one person with one machine. When that machine is asleep or closed, his workflows do not start, and the overdue email does not go out until he opens the app. For a content-production loop that is the difference between "the app works" and "the app is unreliable".

## Decision
**The schedule, the database and the email sender live in a Cloudflare Worker with a D1 database.** The Electron app is a client of it.

- The Worker runs a Cron Trigger **every minute** and owns the [[Rules engine]].
- D1 is the source of truth for every table. See [[Data model]].
- The app pulls state with `GET /state` and pushes every write over the API. See [[Sync between app and cloud]].
- The engine stays a **shared pure package**, imported by both halves, so the two can never disagree.

## Why
- The loop keeps running when the laptop is closed. That is the actual product promise.
- Overdue chips are correct even for time the app was closed, because the cloud holds the truth.
- A serverless cron costs $0 to $5 a month and needs no server to look after.
- The email is the one notification that must survive the app being dead. It now does.

## Trade-offs
- **The app now needs the network for writes.** No offline write queue in the first version. See [[Sync between app and cloud]].
- **One minute, not thirty seconds.** Cloudflare Cron Triggers fire on whole minutes, in UTC.
- **Cron changes take up to 15 minutes to propagate.** A schedule edit is not instant.
- **Workers Paid is $5/month**, because Workers Free gives 10 ms CPU and that is thin for an SMTP flush.
- **The demo depends on a live Cloudflare account and a working network.** See [[Risks]].
- **Two deployables to keep in step** - the worker and the app - mitigated by sharing the engine package.

## Alternatives considered
- **Keep the scheduler local** and accept missed cycles. Rejected: it quietly breaks requirement #1. See [[Decision - Local first, no cloud]].
- **A small cloud notifier that only emails on a miss, with the local tick still primary.** Rejected for now: it is a good Phase 2 addition if the demo shows the client cares, and it costs less than the full split.
- **A VPS with a real cron.** More control, but it costs money and needs looking after.
- **Supabase.** Familiar, but free projects can pause, which is risky for something that has to fire on time. See [[Decision - Cloudflare over Supabase]].
