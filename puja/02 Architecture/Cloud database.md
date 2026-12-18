---
type: component
status: planned
tags:
  - component
aliases:
  - D1
  - Database
---
# Cloud database

Back to [[Architecture overview]]

**Cloudflare D1**: SQLite hosted next to the [[Cloud worker]]. It is the **source of truth** for the whole app.

- It uses the same SQL dialect as SQLite everywhere else, so the schema is one shape, not two.
- The free plan allows **500 MB per database** and 10 databases per account. This project will use kilobytes.
- **7 days** of point-in-time recovery ("Time Travel") on the free plan.
- Free-plan daily read and write caps apply. One user will not come close to them.
- Keep the [[Scheduler tick]] queries narrow: only fetch rows that are due.

Tables are described in [[Data model]].

The app's local SQLite file is only a **disposable cache** of this, not a second copy of the truth - see [[Sync between app and cloud]].
