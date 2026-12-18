---
type: component
status: planned
tags:
  - component
aliases:
  - Main
  - Background process
  - Backend
---
# Main process

Back to [[Architecture overview]]

The Electron main process. It is the only tier allowed to touch SQLite, SMTP or the OS.

## What lives here
- **SQLite access** through better-sqlite3. One file in the app's user-data directory. See [[Data model]].
- **The scheduler tick**, every 30 seconds, plus one on app ready and one on power resume. See [[Scheduler tick]].
- **The notification outbox** - writes pending notifications, then flushes them. See [[Notification pipeline]].
- **SMTP** via nodemailer. See [[Gmail SMTP]].
- **Tray icon** - Open, count of open runs, pause notifications, quit.
- **Launch at login** - macOS login items, Windows registry entry. See [[Packaging and platforms]].
- **Native notifications** via the Electron Notification API, with click-through into a run.
- **Global hotkeys** - one opens the Now screen; number keys jump between active workflows.
- **Single-instance lock**, and **power-resume** events, which trigger a tick.
- **The IPC bridge** between the renderer and the engine. See [[Desktop app]].

## The rules that only it can enforce
- **No in-memory timers as state.** Sleep, wake, restart and crash all recover from stored state. See [[Status from timestamps]].
- **No duplicate runs.** The unique constraint on `runs (workflow_id, scheduled_start_at)` makes automatic starting idempotent - a repeated tick cannot create a second run.
- **No duplicate emails.** The unique `dedupe_key` on `notification_log` does the same for sends.

## Secrets
SafeStorage, not environment variables and not source. See [[Secrets and tokens]].

Related: [[Rules engine]], [[Notification pipeline]], [[Data model]]
