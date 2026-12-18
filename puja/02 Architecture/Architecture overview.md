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
A small always-on **cloud part** owns the schedule, the database and the email sender. The **desktop app** is the client: it draws the countdowns, takes input, and fires the OS notifications the app is allowed to fire.

## Diagram
```mermaid
flowchart LR
  subgraph PC[Client's computer]
    APP[Desktop app<br/>Electron + React]
    CACHE[(Local SQLite<br/>disposable cache)]
    APP --- CACHE
  end
  subgraph CF[Cloudflare]
    W[Cloud worker<br/>API + cron + engine]
    DB[(Cloud database<br/>D1)]
    W --- DB
  end
  APP <-- HTTPS + API key --> W
  W -- every minute --> MAIL[Email service<br/>Gmail SMTP]
  MAIL --> INBOX[Client's inbox]
  APP --> OS[OS notifications<br/>Electron Notification API]
```

## The stack
| Part     | Choice                                                          | Note                                                    |
| -------- | --------------------------------------------------------------- | ------------------------------------------------------- |
| Shell    | Electron (latest stable)                                       | [[Decision - Electron over Tauri]]                     |
| UI       | React + TypeScript + Vite                                       | [[Desktop app]]                                         |
| State    | zustand - renderer holds a read model only                      | [[Desktop app]]                                         |
| Rules    | One shared engine package, imported by the worker and the app   | [[Rules engine]]                                        |
| Storage  | Cloudflare D1 (SQLite) - the source of truth                    | [[Cloud database]] · [[Data model]]                     |
| Cache    | Local SQLite, disposable, rebuilt from the cloud                 | [[Sync between app and cloud]]                          |
| Sched.   | Cloudflare Cron Trigger, every minute, UTC                      | [[Scheduler tick]]                                      |
| Email    | nodemailer over Gmail SMTP (STARTTLS, App Password)             | [[Gmail SMTP]]                                          |
| Secrets  | Worker secrets + Electron safeStorage                           | [[Secrets and tokens]]                                  |
| Notify   | Email from the worker; OS notifications from the app             | [[Notification pipeline]]                               |
| Tests    | vitest with a fake clock                                         | [[Rules engine]]                                        |
| Package  | electron-builder - DMG for macOS, NSIS for Windows               | [[Packaging and platforms]]                             |

## The two halves
**The cloud half** is the only writer. The [[Cloud worker]] runs the [[Rules engine]], opens runs, writes deadlines, marks steps overdue and sends the emails. The [[Cloud database]] holds the truth.

**The app half** is a client. The [[Desktop app]] pulls state, renders it, and pushes the user's actions back over the API. It keeps a disposable local cache so the window opens instantly.

## The one direction of dependency
The engine is **pure TypeScript**. It is imported by both halves, and it depends on nothing but an injected clock - no Electron, no SQL, no `Date.now()`. The worker writes; the app only reads.

## Why this shape
The engine takes an **injected clock**. That buys two things: real unit tests against a fake clock, and a **demo mode in which one minute equals one hour**, so the client can watch a loop fire and a step go overdue inside a meeting. See [[Rules engine]].

The cloud half exists so that the loop keeps running when the laptop is closed. That is the whole point: a workflow starts on its schedule whether or not the app is open.

## What this costs
- The app now **needs the network**. Writes fail loudly when there is no connection. See [[Sync between app and cloud]].
- The demo now depends on a **live Cloudflare account and a working connection**. See [[Risks]].
- **Workers Paid is $5/month**, because Workers Free gives 10 ms CPU and that is thin for an SMTP flush. See [[Risks]].
- Two deployables to keep in step - the worker and the app - mitigated by sharing the engine package.

Related: [[Decision - Cloud owns the schedule]], [[Sync between app and cloud]], [[Scheduler tick]]
