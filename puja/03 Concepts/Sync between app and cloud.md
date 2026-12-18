---
type: concept
status: draft
tags:
  - concept
aliases:
  - Sync
  - Offline mode
---
# Sync between app and cloud

Back to [[00 Home]]

The **[[Cloud database]] is the source of truth**. The [[Desktop app]] keeps a local SQLite copy so it opens instantly and works offline.

## Simple rules (good enough for one user)
1. When the app opens or regains internet: `GET /state`, then replace the local copy.
2. When he changes something: write it locally, show it immediately, then send it to the [[Cloud worker]].
3. If he's offline: put the change in an `outbox` table and send it when he's back online.
4. Conflicts: **last change wins**, using `updated_at`. There's only one user, so conflicts are rare.
5. Step completions made offline keep their real `completed_at` time, so early or late is still judged correctly (see [[Status from timestamps]]).

## Later, if there are several users or devices
Add real accounts and sign-in, and conflict handling for each record.
