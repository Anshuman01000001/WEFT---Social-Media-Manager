---
type: project
status: active
tags:
  - project
aliases:
  - Demo risks
  - Blockers
---
# Risks to clear first

Back to [[00 Home]] · Source: [[Scope for Dec 20]]

Ordered by how much damage they do if they are not cleared.

## 1. The Gmail sender account - **do this first**
Create the Google account for this purpose. Enable 2-Step Verification.
Generate the App Password. Put it in the worker as a secret.

**Send several test emails to the client's address before the demo.** New
accounts land in spam until they build a little reputation.

> A demo in which the notification email does not appear is the worst possible failure.

See [[Gmail SMTP]], [[Secrets and tokens]].

## 2. The Cloudflare account, and the $5
The worker, the D1 database and the cron trigger all need one account, and
Workers Paid needs a card. **Workers Free gives 10 ms CPU**, which is thin
for a TLS SMTP handshake - do not try to run the email flush on the free tier.

Create the account, enable Workers Paid, create the database, deploy the
worker, and put the API key in both places.

See [[Cloud worker]], [[Cloud database]], [[Gmail SMTP]].

## 3. The demo now needs the network
Since 18 December the demo depends on a live worker and a working
connection - including the demo mode, which runs on the worker's scaled
clock. Test on the actual demo machine, on the actual demo network, before
the meeting.

See [[Decision - Cloud owns the schedule]], [[Sync between app and cloud]].

## 4. The client's operating system
"Both or unknown" means packaging blind. Confirm it now; it also decides
whether the Windows toast click-through needs testing on a packaged build
with an AppUserModelID.

See [[Packaging and platforms]].

## 5. Unsigned builds
Gatekeeper and SmartScreen will both complain. For the demo, run from
source on the demo machine or ship an ad-hoc build.

See [[Packaging and platforms]].

## 6. Email is the highest-uncertainty integration
It is the only integration that can fail outside our code. **Prove one real
email end to end on day one**, before the UI exists.

See [[Gmail SMTP]], [[Notification pipeline]].

## 7. Cron changes take 15 minutes to propagate
Do not change a schedule live in the meeting and expect it to take effect.

See [[Scheduler tick]].
