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
- [ ] [[Rules engine]]: cadence, activation, overdue, completion gating, the 15% early threshold, missed cycles - with a fake clock and a scaled clock
- [ ] [[Data model]]: the six tables in the local SQLite file
- [ ] [[Scheduler tick]]: every 30 seconds, in one transaction, idempotent
- [ ] [[Notification pipeline]]: the outbox, the dedupe key, retry and backoff
- [ ] [[Gmail SMTP]]: the sender account, the App Password, one real email end to end
- [ ] [[Desktop app]]: create, edit and delete workflows and steps; countdown screen; complete step; reward animation
- [ ] [[Main process]]: tray icon, launch at login, native notifications with click-through, global hotkey, single-instance lock
- [ ] [[Packaging and platforms]]: electron-builder DMG and NSIS, unsigned; one packaged build per platform

## The demo mode
The **scaled clock** is a Phase 1 deliverable, not a nice-to-have: one minute
equals one hour, so the client can watch a loop fire and a step go overdue
inside the meeting. See [[Rules engine]].

## Why social analytics waits
Instagram needs a Business account plus Meta app review; TikTok and X are
worse. That does not clear before the 20th. The fallback, if it is wanted
later, is manual or CSV entry charted inside the app - the hard part is
workflow-to-post attribution, not the API. See [[Weekly stats pull]].

## Phase 2: after launch
- [ ] [[Weekly stats pull]] with [[YouTube API]]
- [ ] [[Instagram API]] (Meta app setup takes longer)
- [ ] A weekly report screen in the [[Desktop app]]
- [ ] JSON export of the SQLite file
