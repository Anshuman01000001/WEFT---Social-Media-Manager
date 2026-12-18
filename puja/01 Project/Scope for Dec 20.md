---
type: project
status: active
tags:
  - project
aliases:
  - MVP scope
  - Phase 1
---
# Scope for Dec 20

Back to [[00 Home]] · Source: [[Project brief]]

## Phase 1: ship by the 20th
- [ ] [[Desktop app]]: create, edit and delete workflows and steps; countdown screen; complete step; reward animation
- [ ] [[Cloud worker]] + [[Cloud database]]: store schedules, API for the app
- [ ] [[Every-minute scheduler]]: auto-start workflows, mark steps overdue, send emails
- [ ] [[Email service]]: "workflow started" and "step overdue" emails
- [ ] [[Sync between app and cloud]]: basic version, last change wins
## Why social analytics waits
Each platform needs a developer app, an OAuth connection and token refresh. See [[Secrets and tokens]]. That's realistic in a week, not in three days.
## Phase 2: after launch
- [ ] [[Weekly stats pull]] with [[YouTube API]]
- [ ] [[Instagram API]] (Meta app setup takes longer)
- [ ] Weekly report screen in the [[Desktop app]]
- [ ] Desktop pop-up notifications from the system tray