---
type: integration
status: deferred
tags:
  - integration
aliases:
  - Instagram
  - Meta API
---
# Instagram API

Back to [[00 Home]] · Used by [[Weekly stats pull]]

> **Deferred past the demo.** See [[Weekly stats pull]] for the fallback that does not need any API.

## What to use
- **Instagram API with Instagram Login** (Business Login for Instagram). No Facebook Page needed.
- The account must be **Business or Creator**. See [[Open questions]].
- Permissions: `instagram_business_basic`, `instagram_business_manage_insights`
- Endpoints: account insights (`/{ig-user-id}/insights`) and media insights (`/{media-id}/insights`)

## Tokens
- Login gives a short-lived token (1 hour), which is swapped for a **long-lived token valid for 60 days**.
- Refresh it with `GET /refresh_access_token`. This only works once the token is at least 24 hours old and before it expires.
- **An expired token can't be refreshed**, so he would have to reconnect. The [[Weekly stats pull]] refreshes it every week, well within the 60 days.

## Setup
1. Create a Meta developer app with the Instagram product and Business Login.
2. Redirect URL: the [[Cloud worker]]'s `/connect/instagram/callback`. The worker has a fixed URL to redirect back to, which is why the OAuth flow lives there and not in the app. See [[Secrets and tokens]].
3. Add the client's Instagram account to the app's roles while it's in development. Wider use needs Meta's app review.

Secrets are handled as in [[Secrets and tokens]].
