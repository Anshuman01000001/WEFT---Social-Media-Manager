---
type: decision
status: superseded
date: 2026-12-17
tags:
  - decision
---
# Decision - Local first, no cloud

Back to [[00 Home]] · Affects [[Main process]], [[Data model]], [[Secrets and tokens]]

> **Superseded on 18 December 2026.** The premise was that a local app should not need a server. But requirement #1 - workflows start automatically on their schedule - cannot be honoured while the machine is asleep, and the client is one person with one laptop. The schedule, the database and the email sender now live in a Cloudflare Worker. See [[Decision - Cloud owns the schedule]].

## Context
The product is a local application that runs on the client's machine. The
earlier plan put the schedule, the database and the email sender on a
Cloudflare Worker so they would keep running while the computer was off.

## Decision
**Everything lives in the local app.** One SQLite file, one tick loop in the
main process, one SMTP client. There is no cloud component.

## Why
- The requirement is a local application. A hosted backend breaks it.
- The client is one person with one machine. A sync layer buys nothing and costs the whole offline problem.
- One less system to deploy, monitor and pay for.
- The app keeps running with the window closed via the tray icon and launch at login - which is what the earlier plan was trying to buy.

## Trade-offs
- **If the machine is off, nothing runs.** A cycle that was missed is recorded as a missed cycle with a notification, and the cadence continues unchanged. A fixed cadence with a visible miss beats silent drift. See [[Rules engine]].
- No backup beyond copying one file. See [[Packaging and platforms]].
- No second device, ever, unless that is revisited.

## Alternatives considered
- **Cloudflare Workers + D1 + cron:** always on, and cheap. Rejected - it added a network dependency to every feature, including the ones that must work offline, and it broke the local-application requirement. See [[Decision - Cloudflare over Supabase]].
- **A small VPS:** more control, but it costs money and needs looking after.
- **Supabase:** familiar, but free projects can pause, which is risky for something that has to fire on time.

## What actually happened
This decision stood for one day and was reversed on 18 December 2026. The reasoning above is kept because it explains why the trade-off was made and then unmade: the "runs on the client's machine" requirement was read as *no server*, when it should have been read as *no third-party service the client has to run*. The app is still on the client's machine; the loop just also runs when the machine is off.
