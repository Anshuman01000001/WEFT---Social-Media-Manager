---
type: decision
status: accepted
date: 2026-12-17
tags:
  - decision
---
# Decision - Server collects, app calculates

Back to [[00 Home]] · Affects [[Weekly stats pull]], [[Desktop app]]

> **Paused, not reversed.** The work is Phase 2, but with the [[Cloud worker]] back the split works exactly as first decided: the worker fetches and stores raw numbers, the app calculates the report. See [[Weekly stats pull]].

## Context
Every 7 days we need social media numbers, compared against workflow stats in a report.

## Decision
The [[Cloud worker]] only **fetches and stores raw numbers**. The [[Desktop app]] **calculates the report** when it next opens.

## Why
- It keeps the pull cheap: the worker only fetches and writes rows, it never crunches numbers.
- Report logic can change with an app update alone; the worker does not need redeploying.
- Raw snapshots stay in the [[Cloud database]], so old weeks can be recalculated with new logic.

## Trade-offs
- The report appears only when the app is opened, which is acceptable to the client.
- Which workflows count as "social media" needs a `category` field. See [[Open questions]].
