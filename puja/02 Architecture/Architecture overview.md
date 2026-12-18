---
type: moc
status: active
tags:
  - moc
aliases:
  - System overview
  - Stack
---
# Architecture overview

Back to [[00 Home]]

## The idea in one sentence
An always-on **local desktop app** owns the schedule, the database and the email sender. The renderer is only a view: it shows countdowns and takes input, and never computes a deadline.

## Diagram
```mermaid
flowchart LR
  subgraph APP[Electron app on the client's computer]
    ENG[Rules engine<br/>pure TypeScript, injected clock]
    MAIN[Main process<br/>tick loop, SQLite, SMTP, tray, IPC]
    REND[Renderer<br/>React + Vite, read model]
    DB[(SQLite file<br/>better-sqlite3, in user-data dir)]
    MAIN --> ENG
    MAIN --> DB
    MAIN <-- IPC --> REND
  end
  MAIN -- every 30s --> MAIL[Email service<br/>nodemailer over Gmail SMTP]
  MAIL --> INBOX[Client's inbox]
  MAIN --> OS[OS notifications<br/>Electron Notification API]
```

## The stack
| Part     | Choice                                                          | Note                                                    |
| -------- | --------------------------------------------------------------- | ------------------------------------------------------- |
| Shell    | Electron (latest stable)                                       | [[Decision - Electron over Tauri]]                     |
| UI       | React + TypeScript + Vite                                       | [[Desktop app]]                                         |
| State    | zustand - renderer holds a read model only                      | [[Desktop app]]                                         |
| Storage  | SQLite through better-sqlite3, one local file                   | [[Data model]]                                          |
| Sched.   | Our own tick loop, 30s, in the main process                      | [[Scheduler tick]]                                      |
| Email    | nodemailer over Gmail SMTP (STARTTLS, App Password)             | [[Gmail SMTP]]                                          |
| Secrets  | Electron safeStorage, backed by the OS keychain                  | [[Secrets and tokens]]                                  |
| Notify   | Electron Notification API                                        | [[Notification pipeline]]                               |
| Tests    | vitest with a fake clock                                         | [[Rules engine]]                                        |
| Package  | electron-builder - DMG for macOS, NSIS for Windows               | [[Packaging and platforms]]                             |

## The three tiers, and the one direction of dependency
Nothing may import upward.

- **Rules engine** - pure TypeScript. Loop cadence, step activation, overdue transitions, completion gating, early-reward maths, every "what is due" query. Depends on nothing but an injected clock. No Electron, no SQL.
- **Main process** - SQLite access, the tick, the notification outbox, SMTP, tray icon, launch at login, native notifications, global hotkeys, the IPC bridge. Depends on the engine.
- **Renderer** - every screen, the read model, animations. Depends on IPC only. Never touches SQLite or SMTP.

## Why this shape
The engine takes an **injected clock**. That buys two things: real unit tests against a fake clock, and a **demo mode in which one minute equals one hour**, so the client can watch a loop fire and a step go overdue inside a meeting. On a three-day timeline this is the single highest-value piece to build. See [[Rules engine]].

## What changed from the cloud plan
- The app **does** have to stay running. The tray icon and launch-at-login are load-bearing, not decoration.
- The **source of truth is the local SQLite file**. There is no cloud copy and no sync.
- OAuth for social media is **deferred**, so there are no social tokens to keep off the laptop yet. See [[Secrets and tokens]].
- Email is sent by the app itself, from a Gmail account, with an App Password. See [[Gmail SMTP]].
