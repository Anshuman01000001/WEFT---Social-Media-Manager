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

-> send emails if: 1. a workflow starts, 2. a step runs out of time, 3. when a workflow ends (because that can be automatic), 4. weekly report "ready" (if we're doing that)