---
type: concept
status: planned
tags:
  - concept
aliases:
  - Sync
  - Offline mode
---
# Sync between app and cloud

Back to [[00 Home]]

The [[Cloud database]] is the source of truth. The [[Desktop app]] is a client of the [[Cloud worker]], with a disposable local SQLite cache in front of it.

## The rules (simple enough for one user)
1. **Reads.** The app calls `GET /state` and gets the whole read model: workflows, steps, open runs, step runs, recent notifications, settings. The main process overwrites the local cache with it.
2. **Writes.** Every action - create a workflow, complete a step, change a setting - is one HTTP call that changes the cloud immediately. The renderer never waits on a local write.
3. **Polling, not push.** The app polls every 15 seconds while the window is open, and once on focus, on resume and on wake. Cloudflare cannot push to a desktop app, and polling is simpler than anything that could be.
4. **The cache is disposable.** Delete the local SQLite file and it rebuilds from `GET /state`. It is never the source of truth for anything.
5. **No offline write queue.** If the connection is down, a write fails and the app says so plainly. Queueing writes and reconciling them later is a Phase 2 problem - see [[Open questions]].
6. **Step completions keep their real time.** `completed_at` is stamped when the action reaches the cloud, so early or late is judged correctly. See [[Status from timestamps]].

## What the client gets
- The app opens instantly, even with no network, showing the last known state.
- Writes need a connection. Say so in the UI rather than pretending.

## What it costs
- The app is no longer a self-contained local application. It needs a network and a working Cloudflare deployment to be useful. That is the price of the loop running while the laptop is closed - see [[Decision - Cloud owns the schedule]].
- One more service to keep alive, and a bill.

## Later, if there are several users or devices
Add real accounts and sign-in, and conflict handling for each record.
