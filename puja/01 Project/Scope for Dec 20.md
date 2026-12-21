---
type: project
status: active
tags:
  - project
aliases:
  - MVP scope
  - Phase 1
---
# Scope for Dec 20

Back to [[00 Home]] · Source: [[Project brief]]

## Phase 1: ship by the 20th
- [ ] [[Rules engine]]: cadence, activation, overdue, completion gating, the 30% early threshold, missed cycles - with a fake clock and a scaled clock, as one shared package
- [ ] [[Data model]]: the six tables, migrated into D1
- [ ] [[Cloud worker]]: the API, the cron trigger, the outbox flush, the API key check
- [ ] [[Scheduler tick]]: every minute, in one transaction, idempotent
- [ ] [[Notification pipeline]]: the outbox, the dedupe key, the three channels, retry and backoff
- [ ] [[Gmail SMTP]]: the sender account, the App Password, one real email end to end
- [ ] [[Sync between app and cloud]]: `GET /state`, the write calls, the polling loop, the local cache
- [ ] [[Desktop app]]: create, edit and delete workflows and steps; countdown screen; complete step; reward animation
- [ ] [[Main process]]: the poll loop, the tray icon, launch at login, native notifications with click-through, global hotkey, single-instance lock
- [ ] [[Packaging and platforms]]: electron-builder DMG and NSIS, unsigned; one packaged build per platform; the worker deployed and the database migrated
- [ ] History and Usage: dashboard of runs plus one workflow's run history (Jira KAN-41)
- [ ] General settings: notification email, display time zone, language, date and time format (Jira KAN-49)

**Gui's comments:** History and Usage and General settings moved into Phase 1. The [[Rules engine]] no longer has completion gating or missed cycles (see that note).

## The demo mode
The **scaled clock** is a Phase 1 deliverable, not a nice-to-have: one minute
equals one hour, so the client can watch a loop fire and a step go overdue
inside the meeting. It is a **cloud-side** setting - the worker runs on the
scaled clock and publishes the scale factor in `settings` so the app renders
the same countdown. See [[Rules engine]].

**Gui's comments:** demo mode belongs to the development environment only. It is not a setting the client sees.

## Why social analytics waits
Instagram needs a Business account plus Meta app review; TikTok and X are
worse. That does not clear before the 20th. The fallback, if it is wanted
later, is manual or CSV entry charted inside the app - the hard part is
workflow-to-post attribution, not the API. See [[Weekly stats pull]].

## Phase 2: after launch
- [ ] [[Weekly stats pull]] with [[YouTube API]]
- [ ] [[Instagram API]] (Meta app setup takes longer)
- [ ] A weekly report screen in the [[Desktop app]]
- [ ] An offline write queue, so a step can be completed with no connection
- [ ] A cloud notifier that emails on a missed cycle, as a safety net (**Gui's comments:** no longer needed: missed cycles cannot happen)
- [ ] Linux build (Arch, if possible). **Gui's comments:** moved out of Phase 1.
