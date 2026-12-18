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

Every event is written to `notification_log` as a pending row, then flushed. Nothing sends directly from a rule.

## The channels
| Event             | OS notification | Email | In-app                          |
| ----------------- | --------------- | ----- | ------------------------------- |
| Run started       | yes             | yes   | yes                             |
| Step overdue      | yes             | yes   | yes                             |
| Step due soon     | no              | no    | yes - optional, off by default  |
| Early completion  | no              | no    | yes - with the reward animation |
| Run completed     | no              | no    | yes                             |

## Rules
- **Dedupe key per event and per channel.** A unique index on `notification_log.dedupe_key` is what stops a retry from sending twice.
- **Emails carry the full detail in the body**, not just a link. He may read them on his phone, where a custom-scheme deep link does nothing.
- **Run started text:** "<workflow name> has started. Click to see more details." Clicking deep-links into that run.
- **Failures do not vanish.** A failed send retries with backoff, then surfaces as a tray warning and a red row in the notification centre.
- The outbox is flushed at the end of every tick. See [[Scheduler tick]].

Related: [[Gmail SMTP]], [[Data model]], [[Main process]]
