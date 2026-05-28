# UI Conventions

Shortcut and action panel conventions across both commands.

## Reserved by Raycast (cannot be overridden)

- `↵` — first action in the panel
- `⌘↵` — second action

Both slots stay filled with benign "open" actions so neither auto-fires anything destructive.

## Shortcut conventions

| Shortcut | Action |
|---|---|
| `⌃X` | Remove (Kill Server, Remove from Recents) |
| `⌃⇧X` | Kill All for Project |
| `⌃⌥X` | Kill All Servers (no remember-choice — the nuclear option always confirms) |
| `⌘⇧R` | Restart Server |
| `⌘R` | Refresh |
| `⌘T` | Open in Terminal |
| `⌘⇧F` | Show in Finder |
| `⌘N` | Start Dev Server (from any dashboard row's action panel) |
| `⌘C` | Copy URL / Copy Path |
| `⌘⇧C` | Copy Localhost URL (when a custom domain is in play) |

`⌘D` is officially "Duplicate" in Raycast's keyboard conventions, so we don't use it for destructive operations.

## Dashboard panel order

Restart sits above Kill. Reasons:

1. Restart is the common iterate-on-change action; Kill is end-of-session.
2. Keeps `⌘↵` (second-action auto-binding) from auto-firing Kill — it falls through to Open Localhost URL when a custom domain is present, or Restart otherwise. Both are safe.

Kill stays high in the panel (above bulk-kill actions) rather than at the conventional destructive-at-bottom spot, because:
- Kill on a single server is frequent.
- Raycast paints it red as the visual safety signal.
- The truly high-blast-radius actions (Kill All for Project, Kill All Servers) stay at the bottom in conventional position.

## Preferences placement: extension-level vs per-command

`terminalApp` lives in the **extension-level** `preferences` array in `package.json`, not under either command. Raycast merges extension-level preferences into every command's `getPreferenceValues`, so both **Dev Servers** and **Start Dev Server** read `prefs.terminalApp` unchanged — but the user configures their terminal **once** instead of once per command. "Open in Terminal" exists in both commands and should behave identically, so a shared value is correct.

Everything else stays per-command because it's genuinely command-scoped: `refreshInterval` and the row-visibility toggles only mean something on the dashboard; `autoOpenInBrowser` and `confirmMultiStart` only mean something for Start. Rule: a preference goes extension-level **only** when more than one command reads it and they should always share the value.
