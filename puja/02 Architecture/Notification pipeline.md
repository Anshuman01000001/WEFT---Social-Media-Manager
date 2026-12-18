---
type: component
status: planned
tags:
  - component
aliases:
  - Outbox
  - Notifications
---
# Notification pipeline

Back to [[Architecture overview]]

Every event is written to `notification_log` as a pending row, then delivered. Nothing sends directly from a rule.

## The channels
| Event             | Email | OS notification | In-app                          | Who delivers it |
| ----------------- | ----- | --------------- | ------------------------------- | --------------- |
| Run started       | yes   | yes             | yes                             | worker / app    |
| Step overdue      | yes   | yes             | yes                             | worker / app    |
| Step due soon     | no    | no              | yes - optional, off by default  | app             |
| Early completion  | no    | no              | yes - with the reward animation | app             |
| Run completed     | no    | no              | yes                             | app             |

**The split.** The worker can send email; it cannot fire an OS notification, update the tray badge or deep-link into a run. So the worker writes a row with `channel = 'os'` and the **app** delivers it on its next poll, then marks it delivered.

## Rules
- **One row per event per channel.** A unique index on `notification_log.dedupe_key` is what stops a retry from sending twice.
- **Emails carry the full detail in the body**, not just a link. He may read them on his phone, where a custom-scheme deep link does nothing.
- **Run started text:** "<workflow name> has started. Click to see more details."
- **Failures do not vanish.** A failed email retries with backoff, then surfaces as a tray warning and a red row in the notification centre.
- **An OS notification that was never delivered** - because the app was closed - is delivered when it next opens, not lost.
- The worker flushes the outbox at the end of every tick. See [[Scheduler tick]].

Related: [[Gmail SMTP]], [[Data model]], [[Cloud worker]], [[Main process]]
