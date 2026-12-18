---
type: component
status: planned
tags:
  - component
aliases:
  - Resend
  - Email
---
# Email service -> Ansh redoes

Back to [[Architecture overview]]

**Resend**, called from the [[Cloud worker]] with a single HTTP request.

- Free plan: 3,000 emails a month, **at most 100 a day**. That's plenty for one user's alerts. If every step of every run sent an email, watch the daily cap.
- You need a **verified domain** to send to any address (for example, `alerts@thebrand.com`). See [[Open questions]].
- The API key is stored as a Worker secret. See [[Secrets and tokens]].

## Emails
| Trigger               | Subject idea                                              |
| --------------------- | --------------------------------------------------------- |
| A workflow run starts | "▶ {workflow} has started" + link or hint to open the app |
| A step goes overdue   | "⏰ {step} in {workflow} is overdue"                       |
| Optional: weekly      | "Your weekly report is ready, open the app"               |

Each email is recorded in `notifications_sent` (see [[Data model#Tables]]) so it's never sent twice.

-> send emails only if a step of a workflow times out automatically (to alert the user that he's failed to finish the step within a time frame)

User starts workflow. User makes steps for a workflow and gives each step a pre-determine "deadline" (amount of time to finish step). The workflow's "deadline" is just a sum of all steps. 

Workflows start periodically and automatically with a preset schedule (that is, there will be a gap time between a workflow's scheduled end and the next workflow's scheduled start for any given workflow). Two workflows of the same type cannot overlap, though a workflow can be completed late.

If a workflow starts, its first step can be accomplished in three ways: early, late, or on-time. on-time = within the last 15% of the total amount of time to accomplish the step (e.g if the step is 1-hour long, then if the user completes the step wtihin the last 9 minutes of that step's scheduled end, he's "on-time"). Otherwise, the user is "early," which gives him a nice visual effect and a pretty message. 

When a step is completed, then and only then can the next step be started, though old/late steps can still be completed though new steps have been unlocked. 

-> send emails if: 1. a workflow starts, 2. a step runs out of time, 3. when a workflow ends (because that can be automatic), 4. weekly report "ready" (if we're doing that)