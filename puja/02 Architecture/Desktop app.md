---
type: component
status: planned
tags:
  - component
aliases:
  - Electron app
  - Client app
  - Renderer
---
# Desktop app

Back to [[Architecture overview]]

The **client**. React + TypeScript + Vite in the renderer, zustand for state, Electron as the shell.

## Stack
- **React + TypeScript + Vite** for the screens
- **zustand** for renderer state. The renderer holds a **read model only**; it never computes deadlines or business rules.
- **Tailwind + shadcn/ui** for styling
- **Motion** for transitions when switching workflows
- **Recharts** for the charts, when the analytics fallback is built
- **Electron** as the shell. See [[Decision - Electron over Tauri]].

## What it does
- Every screen below, driven entirely by the state pulled from the [[Cloud worker]]
- Mark a step complete, and show the reward when it finished at least 30% early (**Gui's comments:** was 15%). See [[Rules engine]]
- Show live countdowns, rendered from the `due_at` the worker wrote. See [[Status from timestamps]]
- Fire the OS notifications the worker marked as pending, and deep-link into a run

## What it does NOT do
- Compute a deadline, decide what is due, or decide what counts as early. That is the engine's job, running in the cloud. See [[Rules engine]]
- Own the schedule. The [[Cloud worker]] owns it. See [[Scheduler tick]]
- Send email. Only the worker sends email, so there are no duplicates. See [[Notification pipeline]]
- Keep a second copy of the truth. The local SQLite file is a disposable cache. See [[Sync between app and cloud]]

## Screens
**Now** (primary). Every open run across all workflows, ranked by time to the next deadline. Each card shows the workflow colour, the current step, a countdown ring, overdue chips, a Done button and banked minutes.

**Workflow editor.** Name, colour, steps with estimates, loop interval in days and hours, active toggle, and the computed total estimated time.

**Run detail.** The step timeline with due times, completion times, and early or late marks.

**Notification centre.** History of events with delivery status per channel.

**Settings.** Sender account, recipient, send test email, launch at login, demo mode, reward threshold.

**Tray menu.** Open, count of open runs, pause notifications, quit.

## Fast switching
The client's core complaint is how long it takes to move between workflows.
- A global hotkey opens the Now screen.
- Number keys or the hotkey jump between active workflows.
- Each workflow has its own accent colour, so each mode is visually distinct.
- A "focus one workflow" view hides the others. It is cheap to build and directly serves the hour-scale switching he described.

## Talking to the cloud
The renderer never makes a network call. The main process does, and hands the result over IPC. See [[Main process]] and [[Sync between app and cloud]].

**Commands to the main process:** create / update / delete workflow; add / edit / reorder / delete step; set workflow active; complete step; update settings; send test email; export data.

**Events from the main process:** state changed (the renderer refetches its snapshot from the store); run started; step overdue; notification delivered; notification failed.
