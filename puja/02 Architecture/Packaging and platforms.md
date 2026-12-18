---
type: component
status: planned
tags:
  - component
aliases:
  - Packaging
  - electron-builder
---
# Packaging and platforms

Back to [[Architecture overview]]

## Packaging
electron-builder produces a **DMG** for macOS and an **NSIS installer** for Windows. **Unsigned for the demo.** Signing and notarization come later.

Data lives in the app's user-data directory as a **single SQLite file**, so backup is a file copy. A JSON export is a nice-to-have.

No network access beyond SMTP. No telemetry. No user accounts. Auto-update is out of scope until there is more than one installation.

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
- **Engine unit tests** against a fake clock: cadence, auto-advance, overdue marking, completion gating, the 15 percent threshold, catch-up after a long gap, missed cycles.
- **Scheduler integration test**: run the tick against an in-memory SQLite database and assert that repeated ticks create no duplicate runs and no duplicate notifications.
- **One manual smoke path**: a real email end to end, on day one, before the UI exists. See [[Risks]].

Related: [[Main process]], [[Rules engine]]
