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
| `⌘⇧L` | Start at Login / Don't Start at Login |

`⌘D` is officially "Duplicate" in Raycast's keyboard conventions, so we don't use it for destructive operations.

## Dashboard row order

Newest first, within a section and across sections. A section sorts by its most recently started server, so starting one server promotes its whole project to the top.

This replaced the raw `ps` output order, which is PID order. PID only loosely tracks start time and wraps around, so a server started an hour ago could sort above one started seconds ago. Recency is also what lets the `Starting` section read as one continuous place: a pending row at the top hands off to a server row immediately below it, rather than the new server landing wherever its PID falls.

Ties break on PID, and that is load-bearing rather than cosmetic. `ps lstart` resolves only to the second, so a multi-target start produces identical timestamps; a comparator returning 0 there would leave those rows free to swap places on every poll.

## Dashboard panel order

Restart sits above Kill. Reasons:

1. Restart is the common iterate-on-change action; Kill is end-of-session.
2. Keeps `⌘↵` (second-action auto-binding) from auto-firing Kill; it falls through to Open Localhost URL when a custom domain is present, or Restart otherwise. Both are safe.

Kill stays high in the panel (above bulk-kill actions) rather than at the conventional destructive-at-bottom spot, because:
- Kill on a single server is frequent.
- Raycast paints it red as the visual safety signal.
- The truly high-blast-radius actions (Kill All for Project, Kill All Servers) stay at the bottom in conventional position.

Open in Editor mirrors Open in Terminal but is hidden until the shared Editor App preference is set. Copy Network URL is also conditional: it only appears when the displayed port is bound beyond loopback and the machine has a LAN IP, so the copied URL should be reachable from another device.

View Startup Log is available from server rows, failed start rows, and failure toasts. The detail view follows the log every 2s while open, so it can serve as a live diagnostic surface instead of a static snapshot.

### Synthetic rows

The dashboard's list is not only the output of `fetchServers`. A start or restart in flight gets its own row inside its project's section until its port binds, and one that times out turns red in place (see [Spawn Flow](Spawn-Flow)). Conventions for anything similar:

- **Namespace the id** (`starting:${cwd}`) so it can never collide with a server row's, which is a bare pid.
- **Derive visibility from the real data** in render rather than storing a "resolved" flag, so a synthetic row and the real row it becomes can never both be missing in the same frame. Selection is controlled state here, and a frame with neither row throws the cursor onto a stranger.
- **Keep it out of the `useCachedPromise` data.** The kill and restart handlers all run `optimisticUpdate` filters over that array typed as `DevServer[]`.
- **Set `filtering={{ keepSectionOrder: true }}`** on any list with a section whose position carries meaning, or a search query will reorder it.
- **Widen the `EmptyView` guard** to count synthetic rows too, or a cold-start spawn renders the empty state next to a live row.

Row-level shortcuts may reuse chords from other row types (`⌘L`, `⌘T`) when the two rows never need both meanings at once.

### Toast copy

Prefer a **row** to a toast for anything the user has to act on. A toast's actions vanish when it does, and with the Raycast window closed it degrades to an HUD with no actions at all. Toasts are for progress and for confirmation that something worked.

When a toast is the right surface: it is one line, and the message is dimmed onto the end of the title, so a long title leaves a word or two of message visible. Write the **title** as the thing the user needs to know, keep it under roughly 30 characters, and treat the message as expendable detail. When a failure has a known fix, attach it as an action (`Copy Fix Command`) instead of writing the command into the text: actions can't be truncated. See [Spawn Flow](Spawn-Flow) for the table of which failures land where.

## Preferences placement: extension-level vs per-command

`terminalApp`, `editorApp`, and `autoOpenInBrowser` live in the **extension-level** `preferences` array in `package.json`, not under any one command. Raycast merges extension-level preferences into every command's `getPreferenceValues`, so all three commands read the shared values unchanged, and the user configures each once. `autoOpenInBrowser` joined them on 2026-07-07 so the menu bar's Start section could honor it too.

Everything else stays per-command because it's genuinely command-scoped: `refreshInterval` and the row-visibility toggles only mean something on the dashboard; `confirmMultiStart` only means something for Start. Rule: a preference goes extension-level **only** when more than one command reads it and they should always share the value.

**Moving an existing preference between scopes resets every user's value and leaves the old value shadowing inside its former command.** Prefer renaming it when a scope change is unavoidable, and say so in the changelog either way. Full mechanics in [Raycast Quirks](Raycast-Quirks); the cost of learning this is written up in [Auto-Open Investigation](Auto-Open-Investigation).
