---
type: component
status: planned
tags:
  - component
aliases:
  - Packaging
  - electron-builder
  - Deployment
---
# Packaging and platforms

Back to [[Architecture overview]]

## The app
electron-builder produces a **DMG** for macOS and an **NSIS installer** for Windows. **Unsigned for the demo.** Signing and notarization come later.

The local SQLite file is only a cache of the cloud state, so **backup is not a thing the user has to think about** - the [[Cloud database]] is the copy that matters. A JSON export is a nice-to-have.

No telemetry. No user accounts. Auto-update is out of scope until there is more than one installation.

**The app needs the network.** It pulls state from the [[Cloud worker]] and pushes every write there. Reads fall back to the local cache, but writes need a connection. See [[Sync between app and cloud]].

## The cloud
A Cloudflare account, a Worker, a D1 database and a cron trigger. **Workers Paid is $5/month** - Workers Free gives 10 ms CPU, which is thin for the SMTP flush. See [[Risks]].

Deploying the worker and migrating the database is part of "shipping", not a post-launch task. See [[Cloud worker]] and [[Cloud database]].

## Platform differences to handle
**Notification click-through**
- macOS: works from a packaged app.
- Windows: needs a packaged build **with an AppUserModelID** to work reliably.

**Launch at login**
- macOS: login items.
- Windows: registry entry.

**Tray icon**
- macOS: template image, so it adapts to dark and light menu bars.
- Windows: standard icon.

**Unsigned install**
- macOS: right-click, then Open.
- Windows: SmartScreen, then More info, then Run anyway.

## Testing
- **Engine unit tests** against a fake clock: cadence, auto-advance, overdue marking, the 30 percent threshold, catch-up after a long gap, a run ending on its own at its last deadline. **Gui's comments:** completion gating and missed cycles removed; threshold was 15 percent.
- **Scheduler integration test**: run the tick against an in-memory database and assert that repeated ticks create no duplicate runs and no duplicate notifications.
- **One manual smoke path**: a real email end to end, on day one, before the UI exists. See [[Risks]].

Related: [[Main process]], [[Rules engine]], [[Cloud worker]], [[Gmail SMTP]]
