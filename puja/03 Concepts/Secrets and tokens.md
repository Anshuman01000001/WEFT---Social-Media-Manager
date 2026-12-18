---
type: concept
status: active
tags:
  - concept
aliases:
  - API keys
  - Security
  - Keychain
---
# Secrets and tokens

Back to [[00 Home]]

There is no server, so there is no shared API key and no OAuth secret
to worry about yet. Two secrets matter.

## Where each secret lives
| Secret                        | Stored in                                   | Never in         |
| ----------------------------- | ------------------------------------------- | ---------------- |
| Gmail App Password (SMTP)     | Electron safeStorage, backed by the OS keychain | Source code, git |
| Recipient email address       | The `settings` table, in plain text         | -                |

safeStorage is the OS keychain (Keychain on macOS, Credential Manager on
Windows). It is an Electron built-in, so it costs no extra native dependency.

The reward threshold, the demo time scale and the launch-at-login flag are
**not secrets** - they are ordinary rows in `settings`. See [[Data model]].

## Deferred: social media OAuth
There is no YouTube or Instagram OAuth flow yet - the analytics work is
out of scope for the demo. See [[Weekly stats pull]].

When it does come, the constraint is the same: tokens go in safeStorage, never
in source and never in git. A desktop-only app needs a temporary local server
for the OAuth redirect, because there is no always-on URL to redirect back to.
See [[YouTube API]] and [[Instagram API]].

Related: [[Gmail SMTP]], [[Data model]]
