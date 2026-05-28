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

`updateRecentFavicon` short-circuits in two cases, so it's cheap to call on every dashboard render:

- **Unchanged value** — same data URI already stored.
- **Oversized value** — anything over `MAX_FAVICON_BYTES` (24 KB) is *not* persisted. A multi-resolution `.ico` can run 50–100 KB; cached across 30 entries that's a few MB of `LocalStorage` for purely cosmetic icons. Oversized projects simply fall back to the framework-tinted folder in the picker. The live dashboard still renders the real favicon regardless — the cap only governs what we persist for stopped-project icons.

Storage cost with the cap: ≤ 24 KB per entry × 30 entries, and in practice far less (most favicons are 1–10 KB).

## Future scope

- If even the capped favicons grow concerning, move them to a separate `LocalStorage` key so the recents list itself stays small for fast reads.
