---
type: component
status: superseded
tags:
  - component
---
# Email service

**Moved on 17 December 2026.** The subject is now an outside API, so it lives
at [[Gmail SMTP]] - nodemailer over Gmail SMTP with an App Password, instead of
Resend.


## Emails
| Trigger               | Subject idea                                              |
| --------------------- | --------------------------------------------------------- |
| A workflow run starts | "▶ {workflow} has started" + link or hint to open the app |
| A step goes overdue   | "⏰ {step} in {workflow} is overdue"                       |
| Optional: weekly      | "Your weekly report is ready, open the app"               |

Each email is recorded in `notifications_sent` (see [[Data model#Tables]]) so it's never sent twice.

-> send emails only if a step of a workflow times out automatically (to alert the user that he's failed to finish the step within a time frame)

-> send emails if: 1. a workflow starts, 2. a step runs out of time, 3. when a workflow ends (because that can be automatic), 4. weekly report "ready" (if we're doing that)

The notification rules did not change shape: one email when a run starts, one
when a step goes overdue. See [[Notification pipeline]].
