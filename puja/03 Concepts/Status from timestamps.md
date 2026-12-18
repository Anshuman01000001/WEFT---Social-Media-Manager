---
type: concept
status: draft
tags:
  - concept
aliases:
  - Derived status
  - Countdown logic
---
# Status from timestamps

Back to [[00 Home]]

**Idea:** don't run a timer for each step. Store the run's start time and the completion times, then *calculate* everything else whenever it's needed. Laptop closed, app crashed, computer asleep: when anything looks again, the answer is still correct.

## The maths
For a run that started at `S`, with steps 1..n and estimates `e1..en`:
- Deadline of step *i* = `S + e1 + e2 + … + ei`
- **Current step** = the first step not completed
- **Overdue** = now > deadline and the step isn't completed
- **Early (reward)** = completed at or before `deadline − 0.15 × ei` (definition to confirm in [[Open questions]])
- Countdown on screen = deadline − now, refreshed every second in the [[Desktop app]]

## Who uses it
- The [[Desktop app]], to draw countdowns
- The [[Every-minute scheduler]], to decide which overdue emails to send
- Use the same function in both places. Put it in a shared TypeScript file so the app and Worker can never disagree.

## Open point
Whether an overdue step blocks later ones changes the "current step" rule. See [[Open questions]]. -> can only start next step once previous is done.
