# Roadmap

Planned features and improvements. Items marked **(scoped)** have a rough implementation note.

## Shopify integration **(living doc)**

Shopify CLI dev-server support is tracked in [Shopify Integration](Shopify-Integration). Phase 1 detects already-running `shopify theme dev`, `shopify app dev`, and `shopify hydrogen dev` processes. Future phases cover Shopify-aware start/restart support, pure theme roots without `package.json`, and Shopify-specific actions such as opening the theme editor or copying preview links.

## Kill toast with undo **(scoped)**

When the user kills a server (single, project-wide, or global), show a toast confirming what was killed with an **Undo** primary action. Undo restarts the killed server(s) using the same spawn primitives.

- Single kill: toast `"Killed <project>"` with `Undo` action.
- Kill All for Project: toast `"Killed <project> (<N> servers)"` with `Undo` action that restarts all of them in parallel.
- Kill All Servers: toast `"Killed <N> servers across <M> projects"` with `Undo` action that restarts everything.

Implementation hooks already in place:
- The kill handlers in `src/index.tsx` (`kill`, `killProject`, `killAll`) already snapshot the targets before the kill via `mutate`'s optimistic update. The snapshot needs to flow into the toast's `primaryAction.onAction` so undo can reach the cwds.
- Undo restart uses `startDevServer(cwd)`, the same code path the dashboard already drives in the spawn flow.
- The toast must survive whatever revalidation the kill triggers; the existing `mutate` flow is fine (it doesn't tear down the host command).

Open questions:
- How long should the Undo action remain available? Toasts naturally age out; a 10s window via `setTimeout(toast.hide, ...)` is a sensible default.
- Multi-server undo: if the user spawned a new server in the same cwd between Kill and Undo, do we kill the replacement first? Probably not; too magic. Just spawn alongside.
- Should bulk undo confirm? Probably no; the user clearly meant to recover from a bulk kill.

## Default folder for "Choose Folder…" **(scoped)**

A Start-command preference setting the directory the native folder dialog opens in. A user who keeps projects under one root (e.g. `~/Development`) lands there immediately instead of navigating from wherever macOS last opened, saving a few clicks per use.

- **Preference:** `defaultStartFolder`, type `directory` (Raycast renders a native folder picker in preferences), `required: false`, on the `start` command only since it affects nothing else. Title "Default Folder"; description like *"When you use Choose Folder…, the dialog opens here. Leave unset to use the system default."*
- **Wiring:** read `prefs.defaultStartFolder` in `Command`, thread it through `PickerView` → `chooseFolderAndStart` → `pickFolderNative` (all in `src/start.tsx`).
- **AppleScript:** inject `default location (POSIX file "<path>")` into the existing `choose folder` one-liner in `pickFolderNative`. Escape `\` and `"` in the path for the AppleScript string literal.
- **Graceful fallback:** `statSync`-check the configured path first; if it's unset, deleted, or on an unmounted drive, omit `default location` so the dialog falls back to the system default. A stale preference must never make the picker fail.
- **Scope note:** this only changes the dialog's *starting directory*. The user still picks and confirms a project. Don't auto-treat the configured folder as a project (a `~/Development` parent isn't itself a project).
- **Docs on landing:** add the preference to the README Preferences (Start Dev Server) section and a CHANGELOG bullet; update the native-picker entry in [Cleanups](Cleanups) if the `pickFolderNative` shape changes.

## Other items

- **Per-project script override.** Pin a specific `package.json` script per canonical cwd, used when `pickDevScript`'s default heuristic isn't right. Would need a small preference store. See [Script Picker](Script-Picker).
- **Menu-bar mode.** A glanceable count of running servers in the macOS menu bar via a `menu-bar` command + `interval` background refresh. Would reuse `fetchServers` directly.
- **Windows port.** The architecture supports it; platform primitives are isolated. See [Process Detection](Process-Detection) for the suggested mapping.
