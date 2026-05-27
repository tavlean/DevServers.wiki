# Portless

Custom local domain detection. In `src/aliases.ts`.

[Portless](https://github.com/vercel-labs/portless) maps custom local domains to localhost ports. We shell out to `portless list` and surface the named domain (e.g. `myapp.localhost`) as the row title, demoting `localhost:PORT` to a pill accessory.

## Why parse text output, not state files

Portless's `~/.portless/` state files are internal. The text output is its public, human-readable interface — far more stable.

## Hard 3s timeout

The call sits inside `fetchServers`' `Promise.all`. A hung portless daemon would otherwise stall every dashboard refresh. On timeout we fall back to plain `localhost:PORT` rows.

## Optional, not required

Every failure mode — not installed, command-not-found, timeout, parse error — silently returns an empty map. The UI degrades to plain `localhost:PORT` rows. Portless is treated as an enhancement, never a runtime dependency.

## Portless daemon filtered out

The portless proxy daemon itself is a node process out of `node_modules/portless/` that binds 80/443/1355. Without filtering it would appear as a phantom dev server row. See the `tool === "portless"` skip in `fetchServers`.

Child processes spawned by portless (next, vite, etc.) resolve to their own framework binary, so they're shown correctly as themselves rather than as "portless".

## Cross-platform note

The current implementation uses `/bin/zsh -ilc "portless list"`. Windows port would need the equivalent through PowerShell — see [Process Detection](Process-Detection).
