# UI Conventions

Shortcut and action panel conventions across both commands.

## Reserved by Raycast (cannot be overridden)

- `↵`: first action in the panel
- `⌘↵`: second action

Both slots stay filled with benign "open" actions so neither auto-fires anything destructive.

## Shortcut conventions

| Shortcut | Action |
|---|---|
| `⌃X` | Remove (Kill Server, Remove from Recents) |
| `⌃⇧X` | Kill All for Project |
| `⌃⌥X` | Kill All Servers (no remember-choice; the nuclear option always confirms) |
| `⌘⇧R` | Restart Server |
| `⌘R` | Refresh |
| `⌘T` | Open in Terminal |
| `⌘E` | Open in Editor (hidden until Editor App is set) |
| `⌘⇧F` | Show in Finder |
| `⌘N` | Start Dev Server (from any dashboard row's action panel) |
| `⌘C` | Copy URL / Copy Path |
| `⌘⇧C` | Copy Localhost URL (when a custom domain is in play) |
| `⌘⌥C` | Copy Network URL (only when the displayed port is reachable on LAN) |
| `⌘⌥P` | Copy Port |
| `⌘L` | View Startup Log |

`⌘D` is officially "Duplicate" in Raycast's keyboard conventions, so we don't use it for destructive operations.

## Dashboard panel order

Restart sits above Kill. Reasons:

1. Restart is the common iterate-on-change action; Kill is end-of-session.
2. Keeps `⌘↵` (second-action auto-binding) from auto-firing Kill; it falls through to Open Localhost URL when a custom domain is present, or Restart otherwise. Both are safe.

Kill stays high in the panel (above bulk-kill actions) rather than at the conventional destructive-at-bottom spot, because:
- Kill on a single server is frequent.
- Raycast paints it red as the visual safety signal.
- The truly high-blast-radius actions (Kill All for Project, Kill All Servers) stay at the bottom in conventional position.

Open in Editor mirrors Open in Terminal but is hidden until the shared Editor App preference is set. Copy Network URL is also conditional: it only appears when the displayed port is bound beyond loopback and the machine has a LAN IP, so the copied URL should be reachable from another device.

View Startup Log is available from server rows and failure toasts. The detail view follows the log every 2s while open, so it can serve as a live diagnostic surface instead of a static snapshot.

### Toast copy

A toast is one line, and the message is dimmed onto the end of the title, so a long title leaves a word or two of message visible. Write the **title** as the thing the user needs to know, keep it under roughly 30 characters, and treat the message as expendable detail. When a failure has a known fix, attach it as an action (`Copy Fix Command`) instead of writing the command into the text: actions can't be truncated. See [Spawn Flow](Spawn-Flow) for the failure-toast table.

## Preferences placement: extension-level vs per-command

`terminalApp` and `editorApp` live in the **extension-level** `preferences` array in `package.json`, not under either command. Raycast merges extension-level preferences into every command's `getPreferenceValues`, so both **Dev Servers** and **Start Dev Server** read the shared values unchanged, but the user configures each app **once** instead of once per command. "Open in Terminal" and "Open in Editor" exist in both commands and should behave identically, so shared values are correct.

Everything else stays per-command because it's genuinely command-scoped: `refreshInterval` and the row-visibility toggles only mean something on the dashboard; `autoOpenInBrowser` and `confirmMultiStart` only mean something for Start. Rule: a preference goes extension-level **only** when more than one command reads it and they should always share the value.
