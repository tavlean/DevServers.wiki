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

- Background refresh + a menu-bar command surfacing the running-server count. Would reuse `fetchServers` directly. Requires a `no-view`/`menu-bar` command and the `interval` manifest field.
