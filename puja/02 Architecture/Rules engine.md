---
type: component
status: planned
tags:
  - component
aliases:
  - Engine
  - Pure engine
---
# Rules engine

Back to [[Architecture overview]]

Pure TypeScript, in **one shared package** that the [[Cloud worker]] and the [[Desktop app]] both import. No Electron imports, no SQL, no `Date.now()` - it takes an **injected clock** and nothing else.

## Who writes, who only reads
- The **worker is the only writer.** It opens runs, writes `due_at`, activates steps, marks overdue and computes the early reward.
- The **app only reads.** It imports the engine to render a countdown and to sort the Now screen, using the state the worker already decided. It never writes a deadline.

That split is the whole reason the engine can be shared: the same pure functions, but only one caller has the right to change anything.

## Why it is separate
- **Tests.** The engine is pure, so every time-dependent behaviour is testable with a fake clock and no UI. See [[Packaging and platforms]] for the test list.
- **Demo mode.** The same injection point is where "one minute equals one hour" lives, so the client can watch a loop fire inside a meeting.

## What lives here
- Loop cadence: `next_start_at` advances by a fixed interval from the **previous scheduled start**, so the cadence never drifts and daylight saving cannot shift it.
- Step activation: step *k* becomes workable when step *k-1* is completed **or** is past its deadline.
- Completion gating: step *k* can only be marked finished when every earlier step is completed.
- Overdue transitions.
- Early-reward maths: at least 15 percent of a step's **own** estimate before its own deadline. The threshold lives in `settings`.
- Every "what is due" query.

## The rules it enforces
**Loop cadence.** Fixed interval from the previous scheduled start. A "daily at 9am" rule is a *different rule type* and is deferred.

**Step timeline.** At run start, step *k*'s deadline is `run start + sum(estimates for steps 1..k)`. Deadlines are fixed for the life of the run. Finishing a step early banks slack for other workflows instead of pulling later deadlines forward. The alternative, cascading deadlines, makes the end of a run unpredictable and was rejected.

**Activation.** Step *k* becomes workable when step *k-1* is completed OR past its deadline.

**Completion gating.** Step *k* can only be marked finished when every earlier step is completed. An overdue step therefore stays visible as a red chip that can be completed late, **without reward**. This is how "steps move forward automatically" and "a later step can only be confirmed once the previous has finished" can both be true.

**Run closure.** A run closes only when all of its steps are completed. An overdue step never closes a run automatically.

**Early reward.** A step completed at least 15 percent of its own estimate before its own deadline counts as early. Recorded as banked minutes.

**Missed cycles.** If the previous run is still open when the next cycle fires, the cycle is recorded as **missed** with a notification, and the cadence continues unchanged. A fixed cadence with a visible miss beats silent drift.

> The machine being off is no longer a cause of a missed cycle. That case disappeared when the schedule moved to the cloud. Only "the previous run is still open" remains.

## The injected clock
One interface, four implementations:
- real clock - production, in the worker
- fake clock - vitest
- scaled clock - demo mode, one minute equals one hour
- the same scale factor is published in `settings`, so the app renders countdowns on the same clock the worker is using

Related: [[Status from timestamps]], [[Scheduler tick]], [[Data model]], [[Cloud worker]]
