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
A small always-on **cloud part** owns the schedule, sends emails and collects social stats. The **desktop app** is the interface: it shows the countdowns, takes input and calculates the reports.

## Diagram
```mermaid
flowchart LR
  subgraph PC[Client's computer]
    APP[Desktop app<br/>Tauri + React]
    LOCAL[(Local SQLite<br/>offline copy)]
    APP --- LOCAL
  end
  subgraph CF[Cloudflare - free plan]
    W[Cloud worker<br/>API + cron jobs]
    DB[(Cloud database<br/>D1)]
    W --- DB
  end
  APP <-- HTTPS + API key --> W
  W -- every minute --> MAIL[Email service<br/>Resend]
  MAIL --> INBOX[Client's inbox]
  W -- every 7 days --> YT[YouTube API]
  W -- every 7 days --> IG[Instagram API]
```

## The stack
| Part     | Choice                                                        | Note                                                       |
| -------- | ------------------------------------------------------------- | ---------------------------------------------------------- |
| Desktop  | React, TypeScript, Tailwind, Motion (extra), Recharts (extra) | [[Desktop app]] · [[Decision - Tauri over Electron]]       |
| Server   | Cloudflare Worker with 2 cron triggers                        | [[Cloud worker]] · [[Decision - Cloudflare over Supabase]] |
| Database | Cloudflare D1 (SQLite)                                        | [[Cloud database]]                                         |
| Email    | SMTP                                                          | [[Email service]]                                          |
| Social   | YouTube Data/Analytics, Instagram API with Instagram Login    | [[YouTube API]] · [[Instagram API]]                        |

## What changed from the first plan
- The desktop app **no longer has to run 24/7**. The cloud now handles emails and schedules, so the app can be closed without losing anything. The tray icon is optional and only adds desktop pop-ups.
- The **source of truth moves to the cloud**. The app keeps a local copy for offline use. See [[Sync between app and cloud]].
- Countdowns "keep running" with the computer off because they're **calculated from the start time stored in the cloud**, not from a ticking timer. See [[Status from timestamps]].
- OAuth logins for social media are finished **on the Worker**, so tokens never sit on the laptop. See [[Secrets and tokens]].
