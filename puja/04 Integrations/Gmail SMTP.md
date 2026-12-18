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

**nodemailer** over Gmail SMTP (STARTTLS, App Password), called from the [[Cloud worker]]. No third-party service and no account beyond the sender Gmail.

## Setup
1. Create a Google account **for this purpose**.
2. Enable **2-Step Verification**.
3. Generate an **App Password**.
4. Put the account and the app password into the Worker as secrets. See [[Secrets and tokens]].
5. Set the sender and the recipient address in `settings`.

## Limits that matter
- A free Gmail account allows roughly **500 sends per day**, far above what this app needs.
- **New accounts land in spam** until they build a little reputation. A few warm-up sends to the client's address **before the demo** are essential. See [[Risks]].
- **The TLS handshake costs CPU.** Workers Free gives 10 ms CPU per invocation, which is thin for it. Use Workers Paid. See [[Cloud worker]].

## The rules
- One email when a **run starts** and one when a **step goes overdue**. Everything else is in-app only. See [[Notification pipeline]].
- Emails carry the **full detail in the body**, not just a link - he may read them on his phone, where a deep link does nothing.
- Sends are recorded in `notification_log` with a unique `dedupe_key`, so a retry never sends twice. See [[Data model]].
- A failed send retries with backoff, then surfaces as a tray warning and a red row in the notification centre.

## Why not a hosted email service
Because the spec ruled out third-party services and a Google account is needed anyway. The trade-off is that a brand-new Gmail account starts in spam and has to warm up - which is exactly why it is risk #1 in [[Risks]].

Related: [[Notification pipeline]], [[Secrets and tokens]], [[Risks]]
