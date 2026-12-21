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

**Idea:** don't run a timer for each step. Store the run's start time and the completion times, then *calculate* everything else whenever it's needed. App closed, worker cold, computer asleep: when anything looks again, the answer is still correct.

## The maths
For a run that started at `S`, with steps 1..n and estimates `e1..en`:
- Deadline of step *i* = `S + e1 + e2 + … + ei`
- **Current step** = the first step not completed
- **Overdue** = now > deadline and the step isn't completed
- **Early (reward)** = completed at or before `deadline − 0.30 × ei` (**Gui's comments:** was 0.15)
- Countdown on screen = deadline − now, refreshed every second in the [[Desktop app]]

## Activation and gating
- **Workable** = the previous step is completed OR past its deadline.
- **Completable** = workable. **Gui's comments:** an overdue step does not block later ones. It can still be completed late, with no reward, until the run ends.

## Where the deadline is stored
`step_runs.due_at` is written **once, at run start**, and never moves. Finishing a step early banks slack for other workflows instead of pulling later deadlines forward. The *status* is still derived from timestamps; the *deadline* is not. See [[Data model]] and [[Rules engine]].

## Who uses it
- The [[Cloud worker]] **writes** it: it opens runs, writes `due_at`, activates steps and decides what is overdue.
- The [[Desktop app]] **reads** it: it draws countdowns and sorts the Now screen from the `due_at` the worker already decided. It never computes a deadline of its own.
- Use the same function in both places - one shared engine package - so the app and the worker can never disagree. See [[Rules engine]].

## Run end
**Gui's comments:** a run ends when every step is completed, or on its own when the last `due_at` passes (`timed_out`). Missed cycles cannot happen, because the next run of the same workflow always starts after that. See [[Rules engine]].

## Open point
**Gui's comments:** settled. Overdue does not block. See [[Open questions]].
