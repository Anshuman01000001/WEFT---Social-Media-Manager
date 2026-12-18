---
type: project
status: active
tags:
  - project
aliases:
  - Questions for client
---
# Open questions

Back to [[00 Home]] · Source: [[Project brief]]

## Still open - for the client
1. **Confirm automatic step advancement without confirmation**, and the overdue-blocking rule: a later step becomes *workable* on its own, but can only be *confirmed* once every earlier step is completed. An overdue step stays visible as a red chip and can be completed late, without reward. See [[Rules engine]].
2. **Fixed cadence with a visible missed cycle, or let the loop drift until the previous run closes?** The build assumes fixed cadence with a recorded miss. See [[Rules engine]] and [[Scheduler tick]].
3. **Is one active run per workflow acceptable?** The build assumes yes. Concurrent runs of the same workflow are out of scope.
4. **Does the reward stay as banked minutes, or should it accumulate into streaks?** The build assumes banked minutes.
5. **Which email address should notifications go to?** The sender is a dedicated Google account with an App Password. See [[Gmail SMTP]].
6. **Windows or Mac?** "Both or unknown" means packaging blind, and it decides whether the Windows toast click-through needs testing on a packaged build. See [[Packaging and platforms]].
7. **Which social accounts, and is the Instagram a Business or Creator account?** Deferred past the demo, but the answer changes the Phase 2 estimate. See [[Instagram API]].

## Closed by the 17 December decision
- **"15% early" compared with what?** **Per step**: finishing at least 15% of that step's own estimate before its own deadline. Banked as minutes. See [[Rules engine]].
- **What is the email address / domain?** Superseded - it is a Gmail account, not a domain, so no DNS verification and no deliverability setup. See [[Gmail SMTP]].

## For us
- How do we decide which workflows count as "social media" ones for the report? Possible answer: a `category` field on each workflow. See [[Data model]].
