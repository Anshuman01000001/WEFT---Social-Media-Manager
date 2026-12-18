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
- [[Risks]]: the four things that can still sink the demo

## Architecture
- [[Architecture overview]]: the whole system on one page
- [[Rules engine]]: pure TypeScript, owns every rule about what is due
- [[Main process]]: SQLite, the tick loop, SMTP, the tray, the IPC bridge
- [[Desktop app]]: the React renderer - every screen the client sees
- [[Notification pipeline]]: how an event becomes an email and a toast
- [[Packaging and platforms]]: electron-builder, and what macOS and Windows each need

## Background jobs
- [[Scheduler tick]]: every 30 seconds, opens runs, flags overdue steps
- [[Weekly stats pull]]: deferred past the demo

## Integrations
- [[Gmail SMTP]]: how the notification email actually goes out
- [[YouTube API]]: deferred past the demo
- [[Instagram API]]: deferred past the demo

## Concepts
- [[Data model]]: the six tables in the local SQLite file
- [[Status from timestamps]]: deadlines, activation, completion gating
- [[Time zones]]: UTC everywhere, cadence that cannot drift
- [[Secrets and tokens]]: safeStorage and the Gmail App Password

## Decisions
- [[Decision - Electron over Tauri]]
- [[Decision - TypeScript end to end]]
- [[Decision - Local first, no cloud]]
- [[Decision - Cloudflare over Supabase]] (superseded - kept for the record)
- [[Decision - Server collects, app calculates]] (superseded - kept for the record)
