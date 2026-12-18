---
type: component
status: planned
tags:
  - component
aliases:
  - Main
  - Background process
  - Electron main
---
# Main process

Back to [[Architecture overview]]

The Electron main process. It is the app's half of the client. It no longer owns the schedule, the database or the email sender - the [[Cloud worker]] does. It owns everything the OS gives us.

## What lives here
- **The IPC bridge** between the renderer and the rest of the app.
- **The poll loop** - `GET /state` every 15 seconds while the window is open, and once on focus, on resume and on wake.
- **The local cache** - a SQLite file holding the last known state, so the app opens instantly. It is disposable: delete it and it rebuilds from the cloud. See [[Sync between app and cloud]].
- **The tray icon** - Open, count of open runs, pause notifications, quit.
- **Launch at login** - macOS login items, Windows registry entry. See [[Packaging and platforms]].
- **Native notifications** via the Electron Notification API, with click-through into a run.
- **Global hotkeys** - one opens the Now screen; number keys jump between active workflows.
- **Single-instance lock**, and **power-resume** events, which trigger an immediate poll.
- **safeStorage** for the API key. See [[Secrets and tokens]].

## What it does NOT do
- **Decide anything.** No deadline, no overdue flag, no reward. The [[Rules engine]] runs in the [[Cloud worker]]; the app renders what it is told.
- **Send email.** Only the worker sends email, so there can be no duplicates. See [[Notification pipeline]].
- **Write to the cloud's tables directly.** Every write goes through the API.

## The rules that only it can enforce
- **Never trust the cache.** The local SQLite file is a cache of the last known state, not a second source of truth. On start it is overwritten by `GET /state`.
- **Writes need the network.** A write with no connection fails loudly. There is no offline queue. See [[Sync between app and cloud]].

Related: [[Cloud worker]], [[Desktop app]], [[Sync between app and cloud]], [[Notification pipeline]]
