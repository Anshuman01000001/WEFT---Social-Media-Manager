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

There is one server and one client. Two secrets matter now, and both live in two places.

## Where each secret lives
| Secret                       | Stored in                                                        | Never in          |
| ---------------------------- | ---------------------------------------------------------------- | ----------------- |
| App ↔ Worker API key         | Worker secret + the OS keychain on the laptop                    | Source code, git |
| Gmail App Password (SMTP)    | Worker secret                                                    | The [[Desktop app]] |
| Recipient email address      | The `settings` table, in plain text                              | -                 |

Worker secrets are set with `wrangler secret put NAME`.

safeStorage is the OS keychain (Keychain on macOS, Credential Manager on
Windows). It is an Electron built-in, so it costs no extra native dependency.

The reward threshold, the demo time scale and the launch-at-login flag are
**not secrets** - they are ordinary rows in `settings`. See [[Data model]].

## The API key
One shared key, sent as `Authorization: Bearer <key>` on every request to the [[Cloud worker]].

- It is the only thing standing between the public internet and his workflows, so it must be long and random.
- Rotating it means changing the Worker secret and re-entering it in the app. It is a per-install setting, so a client install gets its own key.
- The app checks it once at startup and refuses to run the scheduler UI without it.

## Deferred: social media OAuth
There is no YouTube or Instagram OAuth flow yet - the analytics work is out of scope for the demo. See [[Weekly stats pull]].

When it does come, the Worker is the natural place for it, because it has a fixed URL to redirect back to. That is exactly why the OAuth token lifetimes in [[Instagram API]] and [[YouTube API]] are workable at all.

Related: [[Gmail SMTP]], [[Data model]], [[Cloud worker]]
