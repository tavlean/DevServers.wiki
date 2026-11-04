# Recents

`LocalStorage`-backed LRU list of projects, key `recent-projects`. Cap 30 entries. Implemented in `src/recents.ts`.

## Write points

- **Running servers, from two surfaces** (`recordRunning`): the dashboard on every poll, and the menu bar on every refresh, which Raycast runs in the background every minute. Both record only folders `canPlanStart` accepts (a package.json dev script or a Shopify root), deduped by cwd. Until 2026-11-04 only the open dashboard recorded, so a project started from a terminal and never seen while the dashboard happened to be open never reached the Start lists; that was the main cause of "my recent project is missing". A running server whose folder cannot be started cold (a `python -m http.server` in Documents, a Rails app) is listed but never becomes a recent, since a recent is a promise the Start picker can start it (added 2026-08-16).
- **Launcher hand-off**: `recordSeenBatch` once before `launchCommand`, so launches that fail to bind a port still leave a recents trace.

## Write discipline (2026-11-04)

- **Writes queue within a command.** `recordSeenBatch`, `updateRecentFavicon` and `removeRecent` each read the whole list, change it, and write it back. The dashboard runs several at once (the poll plus one favicon write per row), and an interleaving used to put back a list read before the poll added a project, dropping it. They now run one behind another through a module-level promise chain. Writes from two different commands are not ordered, but each re-reads storage first.
- **A poll that changes nothing writes nothing.** A project already on file with the same name, branch and tool, seen within the last minute, is skipped, and the write is dropped when nothing qualified. The list carries favicon data URIs (up to 48 KB each, two per entry), so rewriting it on every 1 to 5 second poll was megabytes a minute of storage traffic for timestamps no one could see move.
- A caller that does not know the tool (the launcher hand-off) keeps the one already on file.

## Passive migration

`recordSeenBatch` canonicalizes cwds on every write and merges entries that resolve to the same realpath. Lets stale duplicates from earlier builds self-clean.

The picker also calls `recordSeenBatch([])` on mount to force the migration immediately, so a long-time user's stale entries clean up the first time they open the picker after upgrading.

## Picker filters

- Running entries are hidden in the picker view (the dashboard owns them). They reappear once stopped.
- Entries whose folder no longer exists on disk are hidden this render but kept in storage: a remounted external drive or restored backup brings them back.

## Favicon cache

Each entry optionally carries a favicon data URI, persisted by the dashboard via `updateRecentFavicon` so the picker can show real icons for stopped projects. The full detection + caching story (including the 24 KB `MAX_FAVICON_BYTES` persistence cap and why the cache is keyed by cwd here but by port on the dashboard) lives on the **[Favicons](Favicons)** page.

Storage-relevant takeaway for this layer: a persisted favicon is capped at 24 KB, so the recents store stays small: ≤ 24 KB per entry × 30 entries, and in practice far less.

## Future scope

- If even the capped favicons grow concerning, move them to a separate `LocalStorage` key so the recents list itself stays small for fast reads.
