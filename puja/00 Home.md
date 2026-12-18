---
type: moc
status: active
tags:
  - moc
aliases:
  - Home
  - Start here
---
# Workflow App - Home

This is the **map of content (MOC)** for the project: the hub note that every other note connects back to. Open it first, and open the graph from here.

New to this vault? Read [[How this vault works]] first.

## Project
- [[Project brief]]: what the client asked for
- [[Scope for Dec 20]]: what ships first and what waits
- [[Open questions]]: things to confirm with the client
- [[Risks]]: the things that can still sink the demo

## Architecture
- [[Architecture overview]]: the whole system on one page
- [[Cloud worker]]: the API, the cron trigger, the engine, the email flush
- [[Cloud database]]: D1, where the truth lives
- [[Rules engine]]: pure TypeScript, owns every rule about what is due
- [[Main process]]: the poll loop, the cache, the tray, the OS notifications
- [[Desktop app]]: the React renderer - every screen the client sees
- [[Notification pipeline]]: how an event becomes an email and a toast
- [[Packaging and platforms]]: electron-builder, and what macOS and Windows each need

## Background jobs
- [[Scheduler tick]]: every minute in the cloud, opens runs, flags overdue steps
- [[Weekly stats pull]]: deferred past the demo

## Integrations
- [[Gmail SMTP]]: how the notification email actually goes out
- [[YouTube API]]: deferred past the demo
- [[Instagram API]]: deferred past the demo

## Concepts
- [[Data model]]: the six tables in D1
- [[Status from timestamps]]: deadlines, activation, completion gating
- [[Time zones]]: UTC everywhere, cadence that cannot drift
- [[Sync between app and cloud]]: how the app talks to the worker
- [[Secrets and tokens]]: the API key, the App Password, the worker secrets

## Decisions
- [[Decision - Cloud owns the schedule]]
- [[Decision - Electron over Tauri]]
- [[Decision - TypeScript end to end]]
- [[Decision - Cloudflare over Supabase]]
- [[Decision - Server collects, app calculates]] (the work is deferred, the decision stands)
- [[Decision - Local first, no cloud]] (superseded - kept for the record)
