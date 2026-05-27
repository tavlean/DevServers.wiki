# Recents

`LocalStorage`-backed LRU list of projects, key `recent-projects`. Cap 30 entries. Implemented in `src/recents.ts`.

## Write points

- **Dashboard polling** — `recordSeenBatch` on every poll, dedupes by cwd within the tick. Primary source: recents auto-populate from your actual running processes without explicit bookmarking.
- **Launcher hand-off** — `recordSeenBatch` once before `launchCommand`, so launches that fail to bind a port still leave a recents trace.

## Passive migration

`recordSeenBatch` canonicalizes cwds on every write and merges entries that resolve to the same realpath. Lets stale duplicates from earlier builds self-clean.

The picker also calls `recordSeenBatch([])` on mount to force the migration immediately, so a long-time user's stale entries clean up the first time they open the picker after upgrading.

## Picker filters

- Running entries are hidden in the picker view (the dashboard owns them). They reappear once stopped.
- Entries whose folder no longer exists on disk are hidden this render but kept in storage — a remounted external drive or restored backup brings them back.

## Favicon cache

Each entry optionally carries a favicon data URI. The dashboard persists it via `updateRecentFavicon` whenever it successfully resolves a favicon for that cwd. The picker reads it back so stopped projects keep their real icons.

`updateRecentFavicon` short-circuits when the value hasn't changed, so it's cheap to call on every dashboard render.

Storage cost: typically 1–10KB per entry × 30 entries ≤ ~300KB total. Well within reasonable `LocalStorage` use.

## Future scope

- If favicon data URIs grow concerning, move them to a separate `LocalStorage` key so the recents list itself stays small for fast reads.
