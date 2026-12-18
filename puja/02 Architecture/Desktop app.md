---
type: component
status: planned
tags:
  - component
aliases:
  - Tauri app
  - Client app
---
# Desktop app

Back to [[Architecture overview]]

## Stack
- **Electron** shell: small installer, low memory use. See [[Decision - Tauri over Electron]].
- **React + Vite + TypeScript** for the screens
- **Tailwind + shadcn/ui** for styling
- **Motion** (formerly Framer Motion) for transitions when switching workflows
- **Recharts** for the weekly report charts
- **Local SQLite** (Tauri `sql` plugin) as an offline copy. See [[Sync between app and cloud]].

## What it does
- Create, edit and delete workflows and steps, then send them to the [[Cloud worker]]
- Show live countdowns calculated with [[Status from timestamps]]
- Mark steps complete, and show the reward when finished at least 15% early (definition in [[Open questions]])
- Fetch raw stats and calculate the weekly report. See [[Decision - Server collects, app calculates]].
- Open the browser to connect YouTube and Instagram (the login finishes on the Worker)

## What it does NOT do
- Send emails. Only the [[Every-minute scheduler]] does, so there are no duplicates.
- Store social media tokens. See [[Secrets and tokens]].
