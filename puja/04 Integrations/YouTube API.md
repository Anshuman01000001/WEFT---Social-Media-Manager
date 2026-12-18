---
type: integration
status: deferred
tags:
  - integration
aliases:
  - YouTube
  - YouTube Analytics
---
# YouTube API

Back to [[00 Home]] · Used by [[Weekly stats pull]]

> **Deferred past the demo.** See [[Weekly stats pull]] for the fallback that does not need any API.

## What to use
- **YouTube Data API v3**: channel and video lists, public counts (views, likes, comments)
- **YouTube Analytics API**: watch time, subscribers gained, views per day
- Scopes: `youtube.readonly`, `yt-analytics.readonly`

## Setup
1. Create a Google Cloud project, turn on both APIs and create an OAuth client (type: web app). Redirect URL: the [[Cloud worker]]'s `/connect/youtube/callback`. The worker has a fixed URL to redirect back to, which is why the OAuth flow lives there and not in the app. See [[Secrets and tokens]].
2. Ask for offline access so you get a **refresh token**.
3. Store tokens as described in [[Secrets and tokens]].

## Gotcha
While the Google app's consent screen is in **Testing**, refresh tokens expire after about 7 days. That breaks a weekly pull. Move the app to **In production**: an unverified app shows a warning screen but works for a small number of users. Or plan to go through Google verification. Check the current rules when you set it up.
