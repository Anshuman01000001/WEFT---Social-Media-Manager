---
type: integration
status: planned
tags:
  - integration
aliases:
  - Gmail
  - nodemailer
  - SMTP
---
# Gmail SMTP

Back to [[00 Home]]

**nodemailer** over Gmail SMTP (STARTTLS, App Password). No third-party service and no account beyond the sender Gmail.

## Setup
1. Create a Google account **for this purpose**.
2. Enable **2-Step Verification**.
3. Generate an **App Password** and store it with safeStorage. See [[Secrets and tokens]].
4. Set the sender and the recipient address in `settings`.

## Limits that matter
- A free Gmail account allows roughly **500 sends per day**, far above what this app needs.
- **New accounts land in spam** until they build a little reputation. A few warm-up sends to the client's address **before the demo** are essential. See [[Risks]].

## The rules
- One email when a **run starts** and one when a **step goes overdue**. Everything else is in-app only. See [[Notification pipeline]].
- Emails carry the **full detail in the body**, not just a link - he may read them on his phone, where a deep link does nothing.
- Sends are recorded in `notification_log` with a unique `dedupe_key`, so a retry never sends twice. See [[Data model]].
- A failed send retries with backoff, then surfaces as a tray warning and a red row in the notification centre.

Related: [[Notification pipeline]], [[Secrets and tokens]], [[Risks]]
