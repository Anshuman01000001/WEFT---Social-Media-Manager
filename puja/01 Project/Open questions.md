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

## For the client
1. **Does an overdue step block the next ones?** The brief says steps move forward automatically, *and* that a later step can only be finished after the previous one. Can he tick step 3 while step 2 is overdue-but-not-done? This affects [[Status from timestamps]].
**Gui's comments:** No, overdue does not block. Step 3 can be ticked while step 2 is overdue; step 2 can still be finished late.
2. **"30% early": early compared with what?** The step's own estimate, or the whole workflow's? Proposed: per step, finishing at least 30% of that step's estimate before its deadline.
-> net estimated time to complete step/workflow
3. **Two runs of the same workflow at once?** What happens if a workflow repeats before the previous run is finished? Skip, stack, or end the old run?
-> stack
**Gui's comments:** Runs of *different* workflows can stack. Two runs of the *same* workflow can never overlap: the repeat interval must be longer than the workflow's total time, and a run ends on its own at its last deadline.
4. **Which social accounts?** YouTube and Instagram only? Is his Instagram a Business or Creator account? It has to be. See [[Instagram API]].
-> for later
5. **Which email address** should notifications go to, and **from which domain**? See [[Email service]].
-> to be determined
6. **Windows or Mac?** See [[Desktop app]].
-> Windows and Mac

## Closed by the 17 December decision
- **"30% early" compared with what?** **Per step**: finishing at least 30% of that step's own estimate before its own deadline. Banked as minutes. See [[Rules engine]]. **Gui's comments:** threshold changed from 15% to 30%.
- **What is the email address / domain?** Superseded - it is a Gmail account, not a domain, so no DNS verification and no deliverability setup. See [[Gmail SMTP]].

## Closed by the 18 December decision
- **Does the loop run when the laptop is closed?** Yes - the schedule moved to the cloud. See [[Decision - Cloud owns the schedule]].

## For us
- How do we decide which workflows count as "social media" ones for the report? Possible answer: a `category` field on each workflow. That field would have its own space in settings to add, delete, edit, See [[Data model]]. -> See sm-dev-notes > Feature Brainstorm on Confluence
