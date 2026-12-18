---
type: project
status: active
tags:
  - project
aliases:
  - Client brief
  - Requirements
---
# Project brief

Back to [[00 Home]]

## The problem
The client runs a clothing/style brand. He has to produce a large volume of creative content to build awareness and community, and he switches between several workflows within a few hours. The app must:
- make **switching between workflows** easy and engaging
- feel **firm** about the next step to do, but **flexible** about multitasking

## Requirements
1. **Workflows**: create, edit and delete at any time. They repeat every *X hours or days* and start automatically on their schedule. See [[Data model#workflows]] and [[Time zones]].
2. **Steps**: each has an estimated duration. The workflow's total time is the sum of its steps. Steps move forward automatically, and a step that runs past its time is marked **overdue**. A step can be completed early. A later step can only be finished after the previous one. See [[Status from timestamps]] and [[Open questions]].
3. **Reward** (extra): a visual reward for finishing a step at least 15% earlier than its deadline. Built in the [[Rules engine]] and shown in the [[Desktop app]].
4. **Emails**: one when a workflow starts and one when a step goes overdue. Sent by the [[Scheduler tick]] through the [[Gmail SMTP]].
5. **Social analytics** (extra, **deferred past the demo**): weekly numbers from social media, compared with workflow stats. The API route needs a Business account and app review, so the likely path is manual or CSV entry charted inside the app. See [[Weekly stats pull]] and [[Open questions]].

## Technical constraints
It must run on the client's own machine, keep working when the window is
closed, and ship as one installable app. It also has to keep the loop
running when the machine is **off**, which means a small cloud worker.
See [[Decision - Cloud owns the schedule]] and
[[Decision - Electron over Tauri]].

## Out of scope (for now)
- Workflows that interact with each other
- Cloud sync and a mobile companion
- Pause, snooze and skip-step

Related: [[Scope for Dec 20]], [[Architecture overview]]
