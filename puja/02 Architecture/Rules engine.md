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

Pure TypeScript. No Electron imports, no SQL, no `Date.now()` - it takes an **injected clock** and nothing else.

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

**Missed cycles.** If the machine was off, or the previous run is still open when the next cycle fires, the cycle is recorded as **missed** with a notification, and the cadence continues unchanged. A fixed cadence with a visible miss beats silent drift.

## The injected clock
One interface, three implementations:
- real clock - production
- fake clock - vitest
- scaled clock - demo mode, one minute equals one hour

Related: [[Status from timestamps]], [[Scheduler tick]], [[Data model]]
