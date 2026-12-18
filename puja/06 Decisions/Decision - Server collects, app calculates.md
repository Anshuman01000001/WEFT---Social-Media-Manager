---
type: decision
status: superseded
date: 2026-12-17
tags:
  - decision
---
# Decision - Server collects, app calculates

Back to [[00 Home]] · Affects [[Weekly stats pull]], [[Desktop app]]

> **Superseded on 17 December 2026.** There is no server any more. The split survives in a local form: raw numbers are stored, and the report is calculated in the app. See [[Decision - Local first, no cloud]] and [[Weekly stats pull]].

## Context
Every 7 days we need social media numbers, compared against workflow stats in a report.

## Decision
The pull only **fetches and stores raw numbers**. The [[Desktop app]] **calculates the report** when it next opens.

## Why
- It keeps the pull cheap, and the report logic changeable without a migration.
- Report logic can change with an app update alone; nothing else needs redeploying.
- Raw snapshots stay in the same SQLite file, so old weeks can be recalculated with new logic.

## Trade-offs
- The report appears only when the app is opened, which is acceptable to the client.
- Which workflows count as "social media" needs a `category` field. See [[Open questions]].
