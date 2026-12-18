---
type: decision
status: accepted
date: 2026-12-17
tags:
  - decision
---
# Decision - TypeScript end to end

Back to [[00 Home]] · Affects [[Rules engine]], [[Main process]], [[Desktop app]]

## Context
One team, three days, and rules that must not drift between the background
process and the UI.

Since 18 December the same rule holds across a bigger seam: the engine is
one shared package, imported by both the [[Cloud worker]] and the
[[Desktop app]]. See [[Decision - Cloud owns the schedule]].

## Decision
**TypeScript, end to end. No Python, no Rust, no second runtime.**

## Why
- One language covers the rules engine, the background process and the UI, so there is no seam between them and no second toolchain to package or debug.
- The team maintains it in a language they already write well.
- Analytics later, if it happens, is rendered inside the app with a TypeScript charting library reading aggregates from the same SQLite file. No separate Python pipeline.

## Trade-offs
- Nothing that Python or Rust does particularly well is available. Nothing in this product needs it.

## Alternatives considered
- **Python for the engine, TypeScript for the UI:** a seam between them, two toolchains, two deployment stories. Rejected.
- **Rust for the engine:** a better engine, but a second toolchain three days before a demo. See [[Decision - Electron over Tauri]].
