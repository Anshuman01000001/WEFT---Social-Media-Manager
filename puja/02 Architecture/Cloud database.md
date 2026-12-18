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

**Cloudflare D1**: SQLite hosted next to the [[Cloud worker]].

- It uses the same SQL dialect as the local SQLite in the [[Desktop app]], so table definitions can be shared.
- The free plan allows up to 500 MB per database. This project will use kilobytes, plus a little more for stats.
- Daily read and write limits apply on the free plan. Keep the [[Every-minute scheduler]] queries narrow: only fetch rows that are due.
- 7 days of point-in-time recovery ("Time Travel") on the free plan

Tables are described in [[Data model]].

-> Make sure to tell him about this limitation.