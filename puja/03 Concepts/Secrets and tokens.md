---
type: concept
status: draft
tags:
  - concept
aliases:
  - OAuth
  - API keys
  - Security
---
# Secrets and tokens

Back to [[00 Home]]

## Where each secret lives
| Secret                       | Stored in                                                        | Never in            |
| ---------------------------- | ---------------------------------------------------------------- | ------------------- |
| App ↔ Worker API key         | Worker secret + the OS keychain on the laptop                    | Source code, git    |
| Google OAuth client secret   | Worker secret                                                    | The [[Desktop app]] |
| Meta (Instagram) app secret  | Worker secret                                                    | The [[Desktop app]] |
| Social access/refresh tokens | [[Cloud database]], encrypted with a key held as a Worker secret | The laptop          |

Worker secrets are set with `wrangler secret put NAME`.

## The OAuth connect flow
1. In the [[Desktop app]] he clicks "Connect YouTube", which opens the browser at `https://<worker>/connect/youtube`.
2. He signs in with Google, which redirects to `https://<worker>/connect/youtube/callback`.
3. The [[Cloud worker]] swaps the code for tokens and saves them.
4. The app shows "Connected" the next time it calls `GET /state`.

The Worker is always online with a fixed URL, so it's a natural place for OAuth redirects. A desktop-only app would need a temporary local server instead.

## Token lifetimes to watch
- [[YouTube API]]: refresh tokens can expire early while the Google app is in **Testing** mode.
- [[Instagram API]]: tokens last 60 days and must be refreshed. The [[Weekly stats pull]] does this.
- 
Note: if runs out, alert user and ask to redo.