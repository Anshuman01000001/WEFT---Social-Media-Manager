---
type: concept
status: draft
tags:
  - concept
aliases:
  - Timezones
  - DST
---
# Time zones

Back to [[00 Home]]

The [[Cloud worker]] runs in UTC epoch milliseconds. The client lives in a local time zone that changes for daylight saving time.

## Rules
- Store every timestamp in **UTC epoch milliseconds** .
- Each workflow stores the user's **IANA time zone** (e.g. `America/Toronto`). See [[Data model#Workflows]].
- **Hour intervals** ("every 6 hours"): add a fixed number of hours in UTC.
- **Day intervals** ("every 2 days at 9:00"): calculate the next start in the *local* time zone, then convert to UTC. This keeps it at 9:00 local time through daylight saving changes.
- Use a library that understands time zones. `Temporal` is built in where available; otherwise use `date-fns-tz`.

Used by the [[Every-minute scheduler]] when it sets `next_start_at`.
