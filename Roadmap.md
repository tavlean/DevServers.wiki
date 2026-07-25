# Roadmap

Rewritten 2026-07-02 as the single authoritative plan. It consolidates the previous roadmap (2026-06-05) with a new feature push: menu bar command, per-server CPU/memory, and Raycast AI tools. Changes from the previous version: the Shopify start/restart section shipped in the 2026-06-10 release and now lives in [Shopify Integration](Shopify-Integration); the one-line "menu-bar mode" idea grew into Phase 1; kill-undo and default-folder kept their scoped notes as Phases 4 and 6; per-project script override moved to "Later, deliberately".

**Current phase: 2 (CPU and memory per server).** Update this line and the checkboxes as phases complete.

## Vision

Project-first dev server control everywhere Raycast reaches: a dashboard for working with servers, a menu bar for glancing at and poking them without opening anything, and AI tools for doing it in plain language. Every surface reuses the same headless core (`src/servers.ts`), so a feature lands once and shows up everywhere.

## Framework findings (Raycast API docs, checked 2026-07-02)

The plan relies on these; doc paths are from developers.raycast.com. Re-verify if the API version moves past ^1.104.

- **Menu bar lifecycle**: `mode: "menu-bar"` commands are not long-lived. Raycast loads the command when the user opens the menu (or on background refresh), waits for `isLoading` to become false, then unloads it. Every menu open re-runs the command, so data can be fetched fresh on open; `Cache` gives an instant stale paint first. (`/api-reference/menu-bar-commands`)
- **Background refresh**: add `"interval": "1m"` to the command manifest. The manifest page documents a 1m minimum while the background-refresh page says 10s; use 1m for store safety. Raycast auto-adds enable/disable preferences, prevents overlapping runs, and timing is inexact on battery. (`/information/lifecycle/background-refresh`, `/information/manifest#command-properties`)
- **Immediate refresh pattern**: after a mutation elsewhere, `launchCommand({ name: "menubar", type: LaunchType.Background })` is the docs-recommended way to refresh a menu bar command right away. (`/api-reference/command`)
- **Menu items**: `MenuBarExtra.Item` gets `onAction` (arbitrary code: `open()`, shell, toasts, `launchCommand`), an Option-key `alternate` item, shortcuts, icons, subtitles. No ActionPanel, no search, no forms, no pagination inside the menu; sections and sparing submenus are the only structure. Items with identical titles at the same level can misfire `onAction`; disambiguate titles. (`/api-reference/menu-bar-commands`)
- **Root-search subtitle**: `updateCommandMetadata({ subtitle: "3 running" })` persists a subtitle under the command in root search. (`/api-reference/command`)
- **AI tools**: declare `tools` in package.json; each maps to `src/tools/<name>.ts` whose default export is the tool function. Input is a single typed object; JSDoc on the type fields is what the AI reads. `Tool.Confirmation<Input>` (exported as `confirmation`) runs before the tool; `Action.Style.Destructive` for kills. Instructions and evals go in `ai.yaml` (recommended over inline package.json); evals run with `npx ray evals` and double as suggested prompts. Tools shipped in API 1.93.0. Users invoke them by @-mentioning the extension in Quick AI / AI Chat, which requires the user to have Raycast AI access. (`/ai/learn-core-concepts-of-ai-extensions`, `/api-reference/tool`, `/ai/write-evals-for-your-ai-extension`)
- **Frecency**: `useFrecencySorting(data, { namespace, key })` from @raycast/utils returns sorted data plus `visitItem`; rankings persist between runs and can be shared across commands via the same namespace and keys. It is a React hook, so it works in view and menu-bar commands but not in plain tool functions. (`/utilities/react-hooks/usefrecencysorting`)
- **No native process stats**: no Raycast API exposes per-PID CPU/memory. Extending our existing `ps` call with extra columns is the documented-adjacent path. List accessories support colored tags/text with tooltips for display. (`/api-reference/utilities`, `/api-reference/user-interface/list`)
- **State sharing**: `Cache` (10 MB default, string data) is shared across commands in the extension and is the right home for server snapshots; `LocalStorage` stays for durable small config (recents already live there). (`/api-reference/cache`, `/api-reference/storage`)
- **Menu bar commands are macOS-only**; irrelevant today (extension is macOS-only) but it pins the Windows port even further out.

## Foundations (designed once, consumed by several phases)

- **F1: Snapshot cache.** Whichever surface runs `fetchServers` writes the result (plus a timestamp) to `Cache` under one key. The menu bar paints instantly from the snapshot, then fetches fresh. The dashboard keeps polling as today and just gains the write. Consumers: Phases 1, 2, 3.
- **F2: Stats in the scan.** `fetchServers`'s existing `ps` invocation gains `ppid`, `%cpu`, and `rss` columns; per-server stats roll up the listening process plus its descendants (dev servers are process trees: package manager → node → workers). One scan, no extra spawns. Consumers: Phases 2, 3 (and menu bar subtitles later if wanted).
- **F3: Frecency namespace.** One `useFrecencySorting` namespace keyed by canonical cwd, shared by the menu bar start section and the Start picker. `visitItem` fires on every successful start regardless of surface. Consumers: Phases 1, 5.

`src/servers.ts` already has zero `@raycast/api` imports (verified 2026-07-02), so menu bar `onAction` handlers and AI tools can call `fetchServers` / `killServer` / `restartServer` / `startDevServer` directly. Keep it that way.

## Phases

Each phase ships independently: code + README + CHANGELOG in one commit series, `npm run lint` clean.

- [x] **Phase 1: Menu bar command** (with F1 and F3). Shipped in the 2026-07-02 release, then polished in the 2026-07-09 release: project-name-first rows, real favicons, and pruning of deleted-folder recents. F1 (snapshot cache) lives in `src/snapshot.ts`; F3 (frecency) is wired in `src/menubar.tsx` and still awaits Phase 5 to reach the Start picker. Decisions documented in [Menu Bar](Menu-Bar).
  - Manifest: `"mode": "menu-bar"`, `"interval": "1m"`. Title shows the running-server count (icon only when zero, so an empty menu bar stays quiet). Tooltip "Dev Servers".
  - Menu: one section per project (matching the dashboard's grouping), one submenu per server titled `name · port` with framework icon; inside: Open in Browser, Open Localhost URL, Restart, Kill, Copy URL, Copy Port, Open in Editor / Terminal (when the preference is set). A final section starts recent projects, frecency-sorted (F3), plus "Open Dashboard" and "Start Dev Server…" items that `launchCommand` the existing view commands.
  - Interaction decisions: kills and restarts run directly in `onAction` against `servers.ts` (no window opens), then background-relaunch the menu bar command to refresh itself and call `updateCommandMetadata` for the root-search subtitle. Starts launch the dashboard with the existing `launchContext` spawn flow instead of spawning inline: the dashboard owns the spawn state machine, bind-polling, and failure toasts (see [Spawn Flow](Spawn-Flow)), and the user gets visible progress for an action whose outcome takes seconds.
  - Guard: `launchCommand` to a disabled command throws; wrap the dashboard→menubar refresh poke in try/catch so users who disable the menu bar item lose nothing.
  - Done when: menu shows live grouped servers with working kill/restart/open/copy; count stays fresh via interval + pokes; recents start from the menu; lint clean; README + CHANGELOG updated.
- [ ] **Phase 1.5: Pending start rows** (specced 2026-07-25, next up)
  - Spawn feedback moves from the toast into the list: each starting project gets a synthetic row (progress ring, `Starting…` tag) that hands off to the real row on bind, or persists as a red `Failed` row with the remedies (View Startup Log, Copy Fix Command, Open in Terminal, Dismiss) when the 15s watchdog fires. Failure toast for starts is removed; success toast stays. Restarts and a Retry action are explicit non-goals for this phase.
  - Full executable spec with locked decisions, edge cases, and acceptance criteria: [Spec: Pending Start Rows](Spec-Pending-Start-Rows). Build on a branch; the 2026-07-25 toast release is in store review.
- [ ] **Phase 2: CPU and memory per server** (with F2)
  - Dashboard rows gain a stats accessory: `4.2% · 182 MB` as secondary text, switching to an orange tag past attention thresholds (exact numbers tunable in the spec; start around 150% CPU / 1.5 GB RSS). Tooltip breaks down the process tree. Toggleable row-accessory preference like the existing ones, default on.
  - Menu bar server submenus show the same numbers as subtitles for free once F2 is in the snapshot.
  - Non-goal: historical graphs. This is a "which one do I kill" glance, not monitoring.
  - Done when: a busy Vite build visibly climbs, numbers match Activity Monitor within a poll interval, lint clean, docs updated.
- [ ] **Phase 3: AI extension tools**
  - Tools: `list-servers` (no confirmation; returns project, framework, port, URL, uptime, stats), `kill-server` (destructive confirmation), `restart-server` (confirmation), `start-server` (resolves a project by name against recents + running set; confirmation shows what will be spawned where). All import from `servers.ts` / `recents.ts` only.
  - `ai.yaml`: instructions telling the AI to call `list-servers` first when a reference is ambiguous ("kill the storefront one"), plus evals with mocks for each tool (`npx ray evals` passing is part of done).
  - Start feedback: tools return text, so `start-server` reports "spawned, watching for the port" and a headless bind-wait (reusing the dashboard's timeout constants) upgrades the reply to the bound URL or a log-path failure within 15s.
  - Done when: "@dev-servers what's running?", "kill the vite server", and "start my shopify theme" work end-to-end in AI Chat; evals pass; store metadata (tool titles/descriptions) reads well.
- [ ] **Phase 4: Kill toast with undo** (scoped 2026-06-05, unchanged)
  - Toast confirming what was killed with an Undo primary action: single kill `"Killed <project>"`; project kill `"Killed <project> (<N> servers)"`; global `"Killed <N> servers across <M> projects"`. Undo restarts via `startDevServer(cwd)`.
  - Hooks already in place: the kill handlers in `src/index.tsx` snapshot targets via `mutate`'s optimistic update; the snapshot flows into `primaryAction.onAction`. ~10s undo window is fine; if the user started a replacement in the same cwd meanwhile, spawn alongside rather than killing it (no magic); bulk undo doesn't re-confirm.
- [ ] **Phase 5: Frecency in the Start picker**
  - Swap the picker's last-seen ordering for the shared F3 frecency sort (falling back to last-seen for never-started entries via `sortUnvisited`). Small; depends on Phase 1 landing F3.
- [ ] **Phase 6: Default folder for "Choose Folder…"** (scoped 2026-06-05, unchanged)
  - `defaultStartFolder` directory preference on the start command; inject `default location (POSIX file "<path>")` into the existing `choose folder` AppleScript in `pickFolderNative`, escaping `\` and `"`. `statSync`-check first and omit on any doubt: a stale preference must never break the picker. Scope: changes the dialog's starting directory only; never auto-treats the folder as a project.

## Next on `pending-start-rows`

The pending-start-rows branch (2026-07-26) shipped starting and restarting rows, newest-first ordering, helper suppression and reaping. These came out of testing it and are queued behind it. See [Spawn Flow](Spawn-Flow).

- **Bug: auto-open never fires on a menu bar start.** Unsolved, four causes already ruled out by experiment. Do not start guessing: read [Auto-Open Investigation](Auto-Open-Investigation) first, which has the reproduction, the ruled-out list, the three surviving hypotheses and a ready instrumentation plan. **This is the highest priority item; it is a broken setting, not a missing feature.**
- **Finder selection from the dashboard.** Selecting folders in Finder and pressing `⌘N` in the dashboard cannot start them. `⌘N` launches Start with `forcePicker`, which skips the Finder probe entirely (see [Spawn Flow](Spawn-Flow), "Entering the Start command"). The frontmost-app gate added later already handles the staleness that `forcePicker` was defending against, so the two now overlap.
  - **Agreed design**: do not drop `forcePicker`. From the dashboard, "start something else" is a common intent, and a Finder selection sitting behind Raycast should never be spawned silently. Instead, when the picker opens and Finder is frontmost with a selection that resolves to project roots, render a section at the top of the picker: `Selected in Finder` → one row, `Start 3 selected folders`, subtitled with their names. `↵` starts them. Explicit, visible before it acts, and identical from `⌘N`, the empty state, or a failed row. Costs one keystroke against a root-search start.
- **Retry on a failed row.** A failed row explains the problem and hands over the fix, then makes the user leave the dashboard to apply it. Deliberately deferred in the original spec because the spawn flow is once-per-mount behind the `spawnFlowFired` ref, but the watch and watchdog effects both key on `spawnState.phase`, so setting the phase back to `spawning` re-arms them. No dependency-array surgery needed.
  - **Open design question, settle before building**: what happens when a second retry starts while the first is still in flight. The phase machine holds one batch, so a naive second retry clobbers the first's `expecting` map. Options are to merge into the existing map (the newcomer then inherits the incumbent's deadline, which is wrong but harmless), to refuse while one is in flight, or to give each pending entry its own deadline, which is the clean answer and the largest change.

## Later, deliberately

- **Non-Node runtime detection** (Deno, Rails, Django, PHP, Go, …): the biggest audience expansion and the biggest detection matrix. Promote once Phases 1–3 ship and store feedback shows demand; design would extend the two-path detection in [Framework Detection](Framework-Detection).
- **Kill Port command**: "kill whatever holds 3000" as a no-view command with an argument. Deliberately Port Manager's turf (see README positioning); promote if users keep asking.
- **Per-project script override** (from 2026-06-05 roadmap): pin a `package.json` script per canonical cwd for when `pickDevScript` guesses wrong. Needs a small pref store; promote on real user misses. See [Script Picker](Script-Picker).
- **Shopify follow-ups**: open theme editor / copy preview link actions. See [Shopify Integration](Shopify-Integration).
- **Per-project Quicklinks**: `Action.CreateQuicklink` for pinned one-keystroke starts. Cheap; promote on request.
- **QR code for the network URL**: scan-to-open on a phone. Needs a bundled QR generator (offline); promote when mobile-testing users ask.
- **Tunnel sharing** (cloudflared / ngrok): expose a dev server publicly from the action panel. New dependency + auth surface; promote on demand.
- **Browser-tab awareness**: focus an already-open localhost tab instead of opening a duplicate, via the Browser Extension API (requires the user to install the Raycast Browser Extension). Spark stage.
- **Windows port**: platform primitives stay isolated (see [Process Detection](Process-Detection)); menu bar commands are macOS-only, which raises the port's cost further. Promote when Raycast-on-Windows matures.

## For future executors

- Assumptions to re-verify before building on them: `servers.ts` has no `@raycast/api` imports; the dashboard owns all spawn lifecycle ([Spawn Flow](Spawn-Flow)); recents live in LocalStorage ([Recents](Recents)); API is ^1.104.
- Verification: `npm run lint` and `ray build -e dist`; manual check via `ray dev`. No test suite exists.
- Every shipped phase updates README, CHANGELOG, this page's checkbox and "Current phase" line, and any wiki page whose claims it changes.
- Docs live in this wiki only; the extension repo must stay documentation-free apart from README/CHANGELOG (it is PR'd to the Raycast Store verbatim). Session context for AI-assisted work: `.claude/PROJECT_BRIEF.md` in the extension repo (gitignored).
- Formatting: never the U+2014 long dash; the U+2013 short dash is fine, including ranges like 200–500ms.
