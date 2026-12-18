---
type: decision
status: accepted
date: 2026-12-17
tags:
  - decision
---
# Decision - Electron over Tauri

Back to [[00 Home]] · Affects [[Desktop app]], [[Main process]], [[Packaging and platforms]]

## Context
The app has to run on the client's own machine, keep working when the window
is closed, and ship as an installable build in days, with a team that writes
one language.

The app is now a client of a cloud worker - see [[Decision - Cloud owns the schedule]] - but the shell choice is unchanged by that.

## Decision
**Electron + React + Vite**, packaged with electron-builder. DMG for macOS,
NSIS for Windows.

## Why
- Electron provides out of the box every always-on capability this product depends on: tray, login item, native notifications with click-through, global shortcuts, single-instance lock, power-resume events, and keychain-backed secret storage.
- One language covers the rules engine, the background process and the UI, so there is no seam between them and no second toolchain to package or debug.
- better-sqlite3 is synchronous, which suits a scheduler that does one short transaction per tick.
- The UI carries the product's core promise - switching workflows in seconds - and React is the toolkit the team is fastest in.

## Trade-offs
- A larger binary and higher memory use than Tauri. Accepted.
- Unsigned builds mean Gatekeeper and SmartScreen both complain at install. See [[Risks]].

## Alternatives considered
- **Tauri (Rust core):** smaller binary, lower memory, better security posture. Rejected because Rust in the build chain with three days left and a TypeScript-only team is a risk with no user-visible payoff. **Revisit if the project gets a real budget.**
- **Native macOS (Swift):** best feel, but single-platform and a new language.
- **PySide6 / Python:** Python handles the engine, the database and SMTP well, but global hotkeys and notification deep-links need platform code, launch at login is manual, and the UI is slower to iterate for a React team.
- **A local web app:** cannot own a tray, a login item, or notifications that survive the browser closing.
