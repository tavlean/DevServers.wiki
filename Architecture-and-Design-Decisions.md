# Architecture and Design Decisions

A design-doc-style overview of the non-obvious choices in this extension. Aimed at a future contributor (or future me) reading the code cold. If something in the source looks weird, the explanation should be here.

This doc is not a tutorial on how Raycast extensions work — it assumes you've read the [Raycast API docs](https://developers.raycast.com/). It's about *why* the code is shaped the way it is.

---

## Two commands, one shared state

The extension exposes two commands in the manifest:

- **`Dev Servers`** (`src/index.tsx`) — `view` mode. The dashboard: lists every running dev server, grouped by project, with all the management actions (kill, restart, open in browser, etc.).
- **`Start Dev Server`** (`src/start.tsx`) — `view` mode. Spawns a new dev server, with three entry points (Finder selection → recents picker → folder picker).

Why two commands and not one?

- Discoverability. A user typing "start" in Raycast root search hits `Start Dev Server` immediately. A user typing "dev" gets both. Having two named verbs surfaces both flows.
- Each command can have its own `subtitle`, `keywords`, and per-command preferences that don't pollute the other.
- The dashboard is a long-lived view (the user keeps it open while iterating); the launcher is a quick-action surface. Different lifecycles want different mental models.

They share state through:
- **`LocalStorage`** (the recents store, the autoOpen-hint counter, favicon cache).
- **`launchContext`** when one command kicks the other off.
- The filesystem itself (running processes are the source of truth — see "The dashboard's source of truth" below).

---

## The dashboard's source of truth

Every other "dev server dashboard" extension I've seen on the Raycast store keeps an internal list of what the user has started through it. This one doesn't. The source of truth is the OS:

- `ps -A` to list every process
- `lsof -iTCP -sTCP:LISTEN` to find which ones are listening on a port
- `lsof -p PID -d cwd` to read each one's working directory
- `git rev-parse --git-common-dir --abbrev-ref HEAD` to group worktrees

This is implemented in `src/servers.ts`. The result: the dashboard sees servers you started in your terminal, servers you started through this extension, servers some other tool started. It doesn't care. Anything listening counts.

Trade-off: ~200–500ms per refresh. That's why the dashboard polls on an interval rather than reading on every render.

Rewriting this from an embedded shell pipeline to pure TypeScript (see `listProcesses`, `listListeners`, `listCwds`) was a 3× speed-up and removed a class of shell-parsing bugs. The structure is intentionally arranged so a Windows port can swap the helpers without touching the aggregation logic — see the comment block at the top of `servers.ts`.

---

## Why the *dashboard* owns the spawn flow (not the Start command)

This is the architectural decision that drove the most iteration. The natural shape would be:

1. User runs `Start Dev Server`
2. Start command checks Finder selection
3. Start command shows confirms ("Restart?", "Start all 3?")
4. Start command kills + spawns
5. Start command navigates to dashboard

We built it that way first. The problem: steps 2–4 take 700ms–1.3s of real wall-clock time (mostly `fetchServers` to know what's already running). During that window the Start command is rendering a blank loading view because there's nothing useful to show yet. The user just stares at a placeholder for over a second.

The fix was inverting it. The Start command now:

1. Probes Finder selection
2. Resolves it to a target list (cwd + name pairs)
3. Calls `launchCommand` to the dashboard with the target list in `launchContext`

That's it. Takes ~70ms. The dashboard then handles:

- Waiting for its own `fetchServers` to complete
- Showing the multi-folder confirm if needed
- Showing the batch restart confirm if needed
- Spawning the targets
- Driving the "Starting…" toast lifecycle until each server binds

The user lands on the dashboard almost immediately and watches everything happen there. Confirms overlay a real view (the dashboard) instead of a blank loading state.

**Why this is also less complex despite sounding bigger:** the dashboard already has the polling loop and `useCachedPromise`-driven `servers` state. Driving the toast off changes to `servers` is two small effects, not a separate rapid-poll setInterval that needs its own teardown logic. See `SpawnPhase` in `src/index.tsx` for the state machine.

---

## The path canonicalization landmine

Symptom (early in development): after starting a dev server, running `Start Dev Server` on the same Finder selection a second time did **not** trigger the "Already running. Restart?" alert. The extension spawned a duplicate server, leaving the old one orphaned.

Cause: path comparisons were using `target.cwd` (whatever string Finder/the form picker handed us) on one side and `s.cwd` from `lsof` (always realpath on macOS) on the other. Any symlink anywhere in the path made the two strings unequal even though they pointed to the same directory.

This bites in several places that don't immediately look path-related:

- Aliased Finder folders, `~/tmp` (resolves to `/private/tmp`), iCloud-synced paths
- The picker filtering out running projects — same comparison, same failure mode
- The recents store accumulating duplicate entries with the same realpath but different surface paths

Fix: every path that comes from a user-facing source flows through `canonicalCwd(p)` in `src/servers.ts`. It's a tiny wrapper around `fs.realpathSync` with a graceful fallback. `findProjectRoot` returns canonical paths. `recordSeenBatch` canonicalizes on every write and passively merges duplicates that resolve to the same realpath, so stale entries from earlier builds self-clean.

If you add new code that compares paths, route them through `canonicalCwd` first.

---

## The spawn primitives

In `src/servers.ts`:

```ts
spawn("/bin/zsh", ["-ilc", `exec ${cmd} ${args.join(" ")}`], {
  cwd,
  detached: true,
  stdio: ["ignore", out, out],
});
child.unref();
```

Why `/bin/zsh -ilc` instead of running `npm` directly?

- Raycast's GUI-app subprocess inherits a minimal `PATH` that doesn't include user-installed tools (nvm, pnpm, bun via Homebrew, etc.).
- `-l` reads `~/.zprofile`; `-i` reads `~/.zshrc`. Most users put their `PATH` additions in one or both.
- Both flags are required because we don't know which file the user uses.

Why `cwd` as a spawn option rather than `cd path && cmd`?

- `cwd` is passed via the OS `spawn` syscall; the path never goes through the shell. Removes one injection surface for paths with quotes/spaces/newlines.

Why `detached: true` + `unref()`?

- The spawned process needs to outlive the extension command's lifetime. Without this, killing the extension would orphan its file descriptors or worse.

Why `SIGKILL`, not `SIGTERM`?

- A graceful-shutdown window leaves a race where the new spawn could race the old process for the same port. `SIGKILL` releases the listener immediately. We then poll `process.kill(pid, 0)` until `ESRCH` to confirm the exit before spawning the replacement. See `killServer` in `src/servers.ts`.

---

## The script picker (chain + heuristic)

`pickDevScript(cwd)` in `src/servers.ts` finds the right `package.json` script to run:

1. Try the canonical name chain: `dev` → `start` → `develop`. First match wins.
2. If none match by *key*, walk the scripts in declared order and inspect each *value* against a token list (`vite`, `next dev`, `astro dev`, `webpack-dev-server`, `nodemon`, `tsx watch`, etc.). First value containing a known dev-server invocation wins.

The heuristic catches monorepo conventions like `dev:web`, `start:dev`, `serve:dev` that the chain wouldn't. The token list is intentionally conservative — patterns like `\bvite\b(?!\s+(?:build|preview|optimize))` exclude obvious non-dev usages so a `build:vite-config` doesn't get picked.

Deterministic: ordering of object entries is preserved in modern V8, so the same `package.json` always picks the same script.

---

## Path comparisons across the codebase

Once `canonicalCwd` is in place, every cross-source comparison just works:

- `Finder selection → resolveTarget → canonicalCwd` → matches `s.cwd` from `lsof`
- `FilePicker → resolveTarget → canonicalCwd` → matches
- `recents entry.cwd` (canonicalized on write) → matches `s.cwd` from `lsof`
- Dashboard's spawn-state-machine `expecting` map (cwds from Finder) → matches `s.cwd` from `lsof` (the watch effect that flips toast to Success)

If a new comparison breaks unexpectedly, suspect a non-canonical path entering the system. Add a `canonicalCwd` call at the entry point.

---

## The toast lifecycle (and why it lives on the dashboard)

The "Starting Artusion…" toast is created by the dashboard's spawn state machine, not by the Start command. There were a few iterations to get here.

**First attempt:** show the toast in the Start command before calling `launchCommand`. The toast flashed for a fraction of a second and disappeared during the navigation transition. The user reported never reliably seeing it.

**Second attempt:** keep the toast in the Start command but `await` something that kept the command alive longer. No clean way to do this — the command is fundamentally short-lived.

**Third attempt (the keeper):** dashboard creates the toast on mount when `launchContext.spawn` is present. The toast lives in the dashboard's command lifecycle, which is exactly where the user is waiting.

The lifecycle is driven by changes to the dashboard's `servers` state, not by a separate `setInterval`:

```ts
useEffect(() => {
  if (spawnState.phase !== "spawning") return;
  // check if every expected cwd appears in `servers`
  // if yes → toast → Success, setTimeout(hide, 2500)
  // if no → wait for next servers update
}, [servers, spawnState]);
```

A separate 15s timeout effect (`if (spawnState.phase !== "spawning") return; setTimeout(...)`) hides the toast silently if not every expected server appears. We don't escalate to a `Failure` tag — the dashboard's list is the source of truth for what actually came up.

While in `pending`/`confirming`/`spawning` phases, the dashboard's main polling cadence accelerates from the user's refresh-interval preference (default 5s) to 1s. The watch effect therefore re-runs every second, picking up the new server within seconds of it binding.

---

## The EmptyView flicker (an unrelated but worth-knowing Raycast quirk)

From the Raycast docs:
> Note that the EmptyView is never displayed if the List's `isLoading` property is `true` and the search bar is empty.

So whenever `useCachedPromise` flips `isLoading=true` for a background revalidation, Raycast hides our custom `EmptyView` and shows its default "no results" placeholder. With our 1s rapid-poll cadence during a spawn, this flickered between the two states every second. Visible and ugly.

The fix is a tiny one-way latch:

```ts
const [hasLoaded, setHasLoaded] = useState(false);
useEffect(() => { if (!isLoading) setHasLoaded(true); }, [isLoading]);
const effectiveLoading = !hasLoaded && isLoading;
<List isLoading={effectiveLoading}>
```

`hasLoaded` flips true after the first successful fetch and never resets. After that, the `<List>` always sees `isLoading=false` regardless of what `useCachedPromise` is doing under the hood. EmptyView stays put through every revalidation. The actual data still updates normally — only the loading *indicator* is suppressed.

---

## Things we tried that didn't work

Documented here so we don't accidentally re-tread them.

### Showing a `Detail` view during the Start command's checking phase

The intent: avoid showing the picker briefly when the user has a Finder selection. Rendered as `<Detail isLoading={true} markdown="# Starting dev server…" />`. The user described it as "absolutely hideous" — too much chrome for what's meant to be a transient state. Reverted to `<List isLoading={true} />` (just the thin loading bar, no big content area).

### A self-contained rapid-poll `setInterval` in the dashboard

An earlier version of the spawn-detection logic ran its own `fetchServers` interval inside a `useEffect`, separate from the dashboard's main polling. It was fragile in two ways:

1. The effect's deps included `expecting` — a fresh array reference every render — so React's cleanup function tore down the interval on every render. The toast kept spinning forever because the interval never lived long enough to match a server.
2. Even with empty deps, it caused double-fetching (rapid-poll + main polling both calling `fetchServers`) and the matching was decoupled from the dashboard's view of the world.

Both went away when the watch logic moved to a `useEffect` over the `servers` state and the polling cadence simply accelerated while expecting.

### Per-target restart confirms in a loop

For a multi-folder selection with multiple already-running targets, we initially showed a separate "Restart X?" alert per target. The user got N popups in a row. Replaced with a single `confirmRestartBatch` that adapts wording based on whether one or many are running, and one or many remain to start. See the `joinNames` helper for the Oxford-comma sentence formatting.

### Showing the picker as the "underlying" view during confirms

Tried always-rendering the picker behind the confirm alerts (in the Start command). Worked but the user saw the picker flash through on every Finder-driven invocation. Replaced with the minimal `<List isLoading={true} />` placeholder and moved the picker into a `phase === "picker"` branch that only fires when there's no Finder selection.

### Showing a Toast.Style.Failure on spawn timeout

Originally, the 15s timeout flipped the toast to red "Some servers didn't bind in time". It made the dashboard look broken — the user already saw an empty list, the toast was redundant noise. Switched to a silent hide.

---

## Raycast quirks worth knowing

These bit us during development. Documented so the next person doesn't lose time to them.

### `launchCommand` has a single-frame flash through root search

Cross-command navigation tears down the current command's view stack before mounting the new one. There's a frame where Raycast's root search is what's drawn. Affects most Raycast extensions that chain commands. Not fixable from extension code alone; Raycast 2 may or may not address it.

If you want to test alternatives: `open("raycast://extensions/<author>/<extension>/<command>")` is a different navigation primitive (goes through the OS URL handler) and might have different transition behavior. Caveat: doesn't carry `launchContext`. You'd need to put the context in `LocalStorage` and have the target read it on mount.

### Toast object mutations propagate to the displayed toast

`toast.title = "..."; toast.style = Toast.Style.Success;` after `await showToast(...)` updates the visible toast. We rely on this for the "Starting…" → "running" transition. As long as the command that *created* the toast is still alive, mutations propagate. Once the command exits, the toast persists but mutations from outside don't propagate.

### `Toast.primaryAction.onAction` needs the command alive to fire

The autoOpen-hint CTA on the toast invokes `openExtensionPreferences()`. The callback only works while the dashboard command is still alive (which it is, since the toast is shown after navigation).

### `useEffect` deps that look stable often aren't

Destructured props (`const expecting = launchContext?.expecting ?? []`) create new array/object identities on every render. `useEffect` with `[expecting, ...]` re-fires on every render, and its cleanup runs every time. We hit this badly with the rapid-poll. Be deliberate about deps — either capture once via `useRef` or use a `useRef(false)` "fired" guard with empty deps.

### `EmptyView` is hidden during `isLoading=true`

Documented in the API but easy to miss. Causes the flicker described above. The `hasLoaded` latch is the workaround.

### StrictMode double-invokes effects in dev

Any state-bearing initial setup needs a `useRef(false)` "already fired" guard to handle React's double-invoke. We use this for the Finder probe (`probedRef`), the spawn flow (`spawnFlowFired`), the recents migration trigger, etc.

### `Icon` enum is documented sparsely

There's no canonical list of `Icon.*` values in the published docs. Some obvious-seeming names don't exist (`Icon.FolderOpen` is not a thing — use `Icon.NewFolder` or `Icon.Folder`). When stuck, grep the type declarations in `node_modules/@raycast/api/types/index.d.ts`.

---

## Recents store

Backed by `LocalStorage`, key `recent-projects`. Shape: `RecentProject[]`, LRU-bounded at 30 entries. See `src/recents.ts`.

Two write points:
- The **dashboard** writes every observed running server via `recordSeenBatch` on every poll (`useEffect` on `servers`). This is the primary mechanism — recents auto-populate from your actual running processes without you doing anything.
- The Start command writes once before `launchCommand`, so that even projects that fail to bind a port (or take a long time to bind) leave a recents trace.

`recordSeenBatch` runs a passive migration on every write: it canonicalizes any non-symlink-resolved entries and merges duplicates that resolve to the same realpath. The picker also calls `recordSeenBatch([])` on mount to force the migration immediately.

The picker filters running entries out of view (the dashboard owns running). Entries whose folder no longer exists on disk are hidden this render but kept in storage — a remounted external drive or restored backup will bring them back.

**Favicon caching**: when the dashboard successfully resolves a favicon for a running server, it persists the data URI onto the recents entry via `updateRecentFavicon`. The picker reads it back and displays the cached favicon even when the server is stopped. Cheap (`updateRecentFavicon` short-circuits when the value hasn't changed), and recents are LRU-capped at 30 so the total storage stays bounded.

---

## Action panel and shortcut conventions

The dashboard and picker share visual language. Shortcuts mirror Raycast conventions:

- `↵` and `⌘↵` are reserved by Raycast for the first two actions. Both slots stay filled with benign "open" actions so neither auto-fires anything destructive.
- `⌃X` = "Remove" (Kill Server, Remove from Recents). `⌘D` is officially Duplicate in Raycast, so we don't use it for destructive ops.
- `⌘⇧R` = Restart Server. `⌘R` = Refresh.
- `⌘T` = Open in Terminal. `⌘⇧F` = Show in Finder. `⌘C` = Copy URL / Copy Path. `⌘⇧C` = Copy Localhost URL when a custom domain is in play.
- `⌃⇧X` = Kill All for Project. `⌃⌥X` = Kill All Servers (asks for confirmation, no remember-choice — the nuclear option always confirms).

Action panel order in the dashboard puts **Restart** above **Kill** because:
- Restart is the common iterate-on-change action; Kill is end-of-session.
- Keeps `⌘↵` (second-action auto-binding) from accidentally firing Kill.
- Both options happen to be "safe-ish" so even an accidental `⌘↵` fall-through is fine.

---

## Custom domains via portless

`src/aliases.ts` shells out to `portless list` via a login shell, parses its plain-text output, and maps each listening port to the custom domains pointed at it. The dashboard then promotes the named domain (e.g. `myapp.localhost`) to the row title and demotes `localhost:PORT` to a pill accessory.

Why portless's text output and not its `~/.portless/` state files? The text output is its public, human-readable interface — far more stable than its internal state files.

Hard 3s timeout on the call because it sits inside `fetchServers`' `Promise.all` and a hung daemon would otherwise stall every dashboard refresh. Any failure (not installed, command-not-found, timeout, parse error) silently falls back to plain `localhost:PORT` rows. Portless is treated as an optional enhancement, not a runtime dependency.

The portless proxy daemon process itself is filtered out of the server list so it doesn't appear as a phantom row — see the `tool === "portless"` skip in `fetchServers`.

---

## Cross-platform notes

Currently macOS-only (`"platforms": ["macOS"]` in the manifest). The code is structured to make a Windows port additive rather than invasive — see the comment block in `src/servers.ts`. Swap the platform primitives (`listProcesses`, `listListeners`, `listCwds`, `fetchAliases`) for Windows equivalents and the aggregation logic stays unchanged.

Suggested Windows replacements (untested):
- `listProcesses` → `Get-CimInstance Win32_Process` via PowerShell
- `listListeners` → `Get-NetTCPConnection -State Listen`
- `listCwds` → `Win32_Process.ExecutablePath` / CWD via WMI
- `fetchAliases` → `powershell -c "portless list"`
- `killServer` → `SIGKILL` and `process.kill(pid, 0)` already map cleanly to `TerminateProcess` / `OpenProcess` on Windows

---

## Open questions / future work

- **The inter-command flash through root.** Discussed above. Out of our control without significant restructuring (split into no-view + view, eliminate the Start command, etc.). Worth revisiting when Raycast 2 stabilizes.
- **Windows port.** The architecture supports it; the work is replacing the platform primitives and testing against Windows process listings.
- **Background refresh / menu-bar mode.** Could surface a glanceable count of running servers in the menu bar. Would reuse `fetchServers` directly.
- **Per-project script override.** Currently we always pick a script via `pickDevScript`. Some users may want to pin a different script per project. Would need a per-project preference store keyed by canonical cwd.
- **`autoOpenInBrowser` for the picker rows.** The preference is wired for the Finder-flow targets. Picker rows currently share the setting. Verify behaviour after a refactor.

---

*This document is meant to grow with the codebase. If you discover a non-obvious decision while reading the code, add a section here.*
