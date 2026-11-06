# Start at Login

Projects marked **Start at Login** start on their own after the Mac restarts. Built 2026-11-04. Code: `src/loginStarts.ts`.

## Who does the starting: the menu bar

An extension cannot register a login item, and Raycast has no "on launch" hook. The menu bar command is the one part of the extension that runs without being asked: Raycast loads it when Raycast itself launches at login, then refreshes it every minute in the background. So its first refresh after a boot is the earliest moment the extension can act, and `startLoginProjectsAfterBoot` runs there, inside the `isLoading` window (a background launch lives only while `isLoading` holds).

Rejected: a LaunchAgent plist per project. It would start servers even with Raycast closed, but it writes files outside Raycast that must be kept in sync and cleaned up when a project is unmarked or the extension is removed. Tavlean prefers simple over fragile automation.

Consequence: the menu bar item must be enabled. The toast shown when a project is marked says so.

## Once per boot

The boot is identified by `kern.bootsessionuuid` (via `sysctl`), stored under `last-handled-boot`. A run whose boot differs from the stored one claims it (writes it) before starting anything. That narrows, but cannot close, the window for two overlapping menu bar runs: LocalStorage has no compare-and-set. No stored boot means the first run of a version with the feature: record it and start nothing. Marking a project also records the current boot when none is stored, so marking before the menu bar's first run still works on the very next restart.

Not `kern.boottime`: macOS shifts it whenever the clock is stepped (an NTP correction after a long sleep, a manual change), which would read as a new boot and restart marked projects mid-day. Changed on 2026-11-05 after review; development builds that stored the old numeric value treat it as no record.

Known edge: if the menu bar is disabled across a restart and re-enabled later, its first run sees a new boot and starts the marked projects at that moment.

## Its own storage, not a recents flag

The list lives under `start-at-login`, separate from `recent-projects`. Recents is a 30-entry LRU that drops what has not run lately, and a project marked to start at login must not silently stop starting because it fell off the end.

## Starts look like any other start

The menu bar spawns directly with `startDevServer` (no dashboard to delegate to at login, and spawning a detached shell is quick enough for the background window). Each start writes a `pending-starts` entry with the usual deadline. The dashboard rehydrates entries whose deadline passed while it was closed and diagnoses them from the spawn log, so a start at login that failed is waiting as a failed row the next time the dashboard opens. Each entry is written right after its spawn, not batched at the end, in case Raycast cuts the background run short.

The menu bar's refresh retires entries whose server has arrived (`resolvingServer`, shared with the dashboard in `pendingStore.ts`). Without that, a login start that succeeded left its entry behind, and the first dashboard open after that server stopped showed it as a failed start.

- In the Start at Login section, a folder `canPlanStart` rejects shows **Can't start**, since login skips it too. Copy Path stays on a missing folder's row so its ↵ never lands on the toggle.

Missing dependencies are installed without asking: nobody is there to answer at login, and marking the project already says "I want this running".

Skipped silently: projects already running (started from a terminal before the menu bar's first refresh), folders that no longer exist, folders with nothing to plan a start from.

## Where it shows

- Start Dev Server: a **Start at Login** section below Recent Projects listing every marked project with Running / Not running / Folder missing. This is the single place that answers "what starts when I restart?", which Tavlean asked for explicitly. It moved here from the bottom of the dashboard on 2026-11-05: the dashboard is about what is running, and starting at login is a kind of starting. Marked projects stay in the recents too (with the power icon) so marking one never moves it, and the section also shows the running and missing ones the recents hide.
- No list in Preferences: Raycast preferences are fixed fields declared in package.json and cannot show a list that changes at runtime. A text field of paths would be a second source of truth that drifts from the toggle.
- Dashboard server rows and Start picker rows: a power icon accessory, and a **Start at Login** / **Don't Start at Login** toggle on `⌘⇧L`. The toggle is hidden on a running server whose folder could not be started from scratch (`canPlanStart` false).
- Menu bar server submenus (added 2026-11-06): the same toggle as the last item, under a separator, hidden by the same `canPlanStart` rule. A menu item has no checkmark, so the label carries the state, as in the dashboard. It writes storage first and then shows a HUD, because a clicked menu bar command stays alive only while Raycast API work is in flight, and this way the HUD never reports a change that did not land. The menu reads the list without adopting writes: a click closes the menu and the next open reads storage again.
