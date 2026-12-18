---
type: moc
status: active
tags:
  - moc
aliases:
  - Home
  - Start here
---
# Workflow App — Home

This is the **map of content (MOC)** for the project: the hub note that every other note connects back to. Open it first, and open the graph from here.

New to this vault? Read [[How this vault works]] first.

## Project
- [[Project brief]]: what the client asked for
- [[Scope for Dec 20]]: what ships first and what waits
- [[Open questions]]: things to confirm with the client

## Architecture
- [[Architecture overview]]: the whole system on one page
- [[Desktop app]]: Tauri app on the client's computer
- [[Cloud worker]]: the small always-on server
- [[Cloud database]]: where schedules and stats live
- [[Email service]]: sends the notification emails

## Background jobs
- [[Every-minute scheduler]]: starts workflows, flags overdue steps, sends emails
- [[Weekly stats pull]]: collects social media numbers every 7 days

## Integrations
- [[YouTube API]]
- [[Instagram API]]

## Concepts
- [[Data model]]
- [[Status from timestamps]]
- [[Sync between app and cloud]]
- [[Time zones]]
- [[Secrets and tokens]]

## Decisions
- [[Decision - Tauri over Electron]]
- [[Decision - Cloudflare over Supabase]]
- [[Decision - Server collects, app calculates]]
