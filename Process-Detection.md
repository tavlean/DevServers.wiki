# Process Detection

The dashboard reads OS state directly. No internal "list of servers we started".

## Sources

- `ps -A` → every process
- `lsof -iTCP -sTCP:LISTEN` → listening sockets, grouped by PID
- `lsof -p PID -d cwd` → cwd for each PID with a listener
- `git rev-parse --git-common-dir --abbrev-ref HEAD` → group worktrees by shared git dir

Implementation in `src/servers.ts::fetchServers`. Steady-state polls are mostly `ps`, `lsof` listener scan, `portless list`, and cheap cache checks.

## Why this shape

The dashboard catches servers started in your terminal, via this extension, via any other tool. Anything listening counts. The source of truth is the OS, so we never go out of sync.

## Aggregation is pure TypeScript

Earlier versions ran an embedded shell pipeline. The current code is ~3× faster and removes a class of shell-parsing bugs (`awk`/`grep` quoting, locale-dependent output, etc.).

## Poll caches

Per-PID metadata (`cwd`, framework, runtime) is cached for the lifetime of the PID. The cache is validated against process start time so PID reuse cannot inherit stale metadata, and steady-state polls skip the cwd `lsof` query and tool-detection regexes.

Git project info is cached per cwd. The invalidation key is the worktree's `HEAD` file mtime, which changes on checkout, so each poll can replace a `git rev-parse` spawn per project with a single `stat`.

## Change detection

The dashboard's redundant-render guard compares PID, port, and branch. Branch is included because a checkout under a still-running server should update the row immediately instead of waiting for the process to restart.

## Helper rows

A dev server's internal sockets must not become rows of their own. `suppressHelperRows` drops a listener on two signals, both of which require an **OS-assigned port** (at or above `EPHEMERAL_PORT_MIN`, 49152). That half never lies: nobody picks 51759 on purpose, so a process listening there is plumbing. A child on a *configured* port stays visible, which is what keeps `workerd` on 8787 under `wrangler dev`, or a Hydrogen storefront under `shopify app dev`, showing as the servers they are.

Given an ephemeral port, any of these hides the row:

1. **Descent.** The process is a descendant of another row's process, within `ANCESTOR_SCAN_DEPTH`. The plain "forked a helper with port 0" case.
2. **Same project.** Some other row on a deliberate port has the same cwd.
3. **Orphaned.** Its parent is init, so whatever launched it is dead.

### Why the second rule exists

Descent alone loses to reparenting. Miniflare's `workerd` is launched by an intermediate process that then exits, so `workerd` is adopted by init and the ancestor walk finds nothing above it but pid 1. Two of them per `vite dev` surfaced as extra servers of a SvelteKit + Cloudflare project.

They were not merely noisy. **Restart on a helper row killed `workerd` and started a second dev server for the same folder, leaving the first running.** Repeat and the project accumulates dev servers, each on the next port up, with a fresh pair of helpers each time. Observed on a real project as four rows where one belonged.

### Why the third rule exists

The second rule needs a living server to point at, and the nastiest case is the one where there isn't one. A project whose dev server died leaves its `workerd` behind holding an ephemeral port, and that lone orphan rendered as a project "running" one server on localhost:57018: reported as up when nothing of it was, with a Kill that did nothing, since orphaned `workerd` ignores SIGTERM. An ephemeral port plus a dead parent is not a dev server anyone started (added 2026-07-26).

What survives all three rules is an ephemeral-port listener with a **living** parent that we are not showing: somebody's own tool, which we have no business hiding. A row is the honest answer there.

### Helpers are reaped, because hiding them was not enough

Killing a dev server does not take its reparented helpers with it: they are nobody's children by then, so they keep running and holding their ephemeral ports until the machine restarts. Two more accumulated per restart.

Suppression alone could not cover this, and the reason is worth keeping. **Rule 2 is only true while a real server is listening**, and a restart is precisely the moment that stops being true. So the entire accumulated pile surfaced in the gap between the old server dying and the new one binding, then vanished when the new one came up. Observed as sixteen rows flashing in and out on the fourth restart of one project.

`reapProjectHelpers` in `src/servers.ts` closes it. It runs at the top of `startDevServer` (so every spawn path, including a restart's respawn, clears the project's leftovers first) and after every user kill: the dashboard's single, per-project, and Kill All flows, and the menu bar's Kill items. It **backs out entirely if any listener on a deliberate port still has that cwd**, so a project running two dev servers keeps the survivor's plumbing. SIGTERM, not SIGKILL: this is cleanup, not a port we are racing to reclaim.

Reaping is hygiene layered on top of the kill the user asked for, so every failure inside it is swallowed. It must never turn a successful kill into a failed one.

## Displayed-port LAN exposure

A PID can listen on several sockets. The displayed port is the lowest listener, and `lanExposed` is tied to that displayed port's socket, not any socket owned by the process. Otherwise a loopback-only HTTP server with a wildcard HMR socket could incorrectly offer Copy Network URL.

## Cross-platform port plan

Platform primitives are isolated in named functions: `listProcesses`, `listListeners`, `listCwds`, `fetchAliases`. Swap them for Windows equivalents and the aggregation logic stays unchanged.

Suggested mapping (untested):

| macOS | Windows |
|---|---|
| `ps -A` | `Get-CimInstance Win32_Process` |
| `lsof -iTCP -sTCP:LISTEN` | `Get-NetTCPConnection -State Listen` |
| `lsof -p PID -d cwd` | `Win32_Process` cwd via WMI |
| `portless list` (via zsh) | `portless list` (via PowerShell) |

`killServer` (SIGKILL + `process.kill(pid, 0)`) already maps cleanly to `TerminateProcess`/`OpenProcess` on Windows.

## Future scope

- Per-server CPU/memory stats via extra `ps` columns rolled up over the process tree (Roadmap Phase 2, foundation F2).
