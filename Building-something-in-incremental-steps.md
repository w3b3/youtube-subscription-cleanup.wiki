# This is gold to me!

## Build order (milestones)

Each milestone is a coherent commit on `main`. The POC is "done" after M6.

**M1 — Skeleton & DB.** `npm init`, Express on 8787, Vite client serving a "hello" page, SQLite migrations run on boot, `.env.example` documented.

**M2 — OAuth round trip.** `/api/auth/start`, `/api/auth/callback`, `/api/auth/status`. Sign in, see your email displayed, refresh token persisted. Verifies the unverified-app warning is the only friction.

**M3 — Sync.** `/api/sync` paginates `subscriptions.list`, upserts `channel` rows. UI shows "Imported N channels." This is the first moment we hit the YouTube API meaningfully — confirms scope/quota assumptions.

**M4 — Buckets + DnD.** Bucket CRUD APIs. Client renders Ungrouped canvas + bucket columns. Native HTML5 DnD wired up (`draggable`, `onDragStart`, `onDragOver`, `onDrop`). `PATCH /api/channels/:id` persists every drop. Reload → state intact.

**M5 — Unsubscribe preview + execute.** Preview endpoint computes quota estimate. Execute endpoint streams SSE; client shows a progress bar and per-channel checkmarks. 404 handled as `stale_404`. Channels mark `unsubscribed` and gray out in their bucket.

**M6 — Polish for definition-of-done.** Search/filter on Ungrouped, error-count summary after unsubscribe runs, "last synced X ago" indicator, JSON export of the SQLite contents.

Out of scope for the POC build: testing framework, CI, deployment. This runs on Daniel's laptop via `npm run dev`.