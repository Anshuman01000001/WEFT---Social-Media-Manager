---
type: decision
status: accepted
date: 2026-12-17
tags:
  - decision
---
# Decision - Server collects, app calculates

Back to [[00 Home]] · Affects [[Weekly stats pull]], [[Desktop app]]

## Context
Every 7 days we need social media numbers, compared against workflow stats in a report.

## Decision
The [[Cloud worker]] only **fetches and stores raw numbers**. The [[Desktop app]] **calculates the report** when it next opens.

## Why
- It keeps the Worker within the free plan's 10 ms CPU per run.
- Report logic can change with an app update alone; the server doesn't need redeploying.
- Raw snapshots stay in the [[Cloud database]], so old weeks can be recalculated with new logic.

## Trade-offs
- The report appears only when the app is opened, which is acceptable to the client.
- Which workflows count as "social media" needs a `category` field. See [[Open questions]].
