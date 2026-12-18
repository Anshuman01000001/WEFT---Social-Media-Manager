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
Generate the App Password. Store it with safeStorage.

**Send several test emails to the client's address before the demo.** New
accounts land in spam until they build a little reputation.

> A demo in which the notification email does not appear is the worst possible failure.

See [[Gmail SMTP]], [[Secrets and tokens]].

## 2. The client's operating system
"Both or unknown" means packaging blind. Confirm it now; it also decides
whether the Windows toast click-through needs testing on a packaged build
with an AppUserModelID.

See [[Packaging and platforms]].

## 3. Unsigned builds
Gatekeeper and SmartScreen will both complain. For the demo, run from
source on the demo machine or ship an ad-hoc build.

See [[Packaging and platforms]].

## 4. Email is the highest-uncertainty integration
It is the only integration that can fail outside our code. **Prove one real
email end to end on day one**, before the UI exists.

See [[Gmail SMTP]], [[Notification pipeline]].
