# Roadmap

Planned features and improvements. Items marked **(scoped)** have a rough implementation note.

## Kill toast with undo **(scoped)**

When the user kills a server (single, project-wide, or global), show a toast confirming what was killed with an **Undo** primary action. Undo restarts the killed server(s) using the same spawn primitives.

- Single kill: toast `"Killed <project>"` with `Undo` action.
- Kill All for Project: toast `"Killed <project> (<N> servers)"` with `Undo` action that restarts all of them in parallel.
- Kill All Servers: toast `"Killed <N> servers across <M> projects"` with `Undo` action that restarts everything.

Implementation hooks already in place:
- The kill handlers in `src/index.tsx` (`kill`, `killProject`, `killAll`) already snapshot the targets before the kill via `mutate`'s optimistic update. The snapshot needs to flow into the toast's `primaryAction.onAction` so undo can reach the cwds.
- Undo restart uses `startDevServer(cwd)` — the same code path the dashboard already drives in the spawn flow.
- The toast must survive whatever revalidation the kill triggers; the existing `mutate` flow is fine (it doesn't tear down the host command).

Open questions:
- How long should the Undo action remain available? Toasts naturally age out; a 10s window via `setTimeout(toast.hide, ...)` is a sensible default.
- Multi-server undo: if the user spawned a new server in the same cwd between Kill and Undo, do we kill the replacement first? Probably not — too magic. Just spawn alongside.
- Should bulk undo confirm? Probably no — the user clearly meant to recover from a bulk kill.

## Other items

- **Per-project script override.** Pin a specific `package.json` script per canonical cwd, used when `pickDevScript`'s default heuristic isn't right. Would need a small preference store. See [Script Picker](Script-Picker).
- **Menu-bar mode.** A glanceable count of running servers in the macOS menu bar via a `menu-bar` command + `interval` background refresh. Would reuse `fetchServers` directly.
- **Windows port.** The architecture supports it; platform primitives are isolated. See [Process Detection](Process-Detection) for the suggested mapping.
