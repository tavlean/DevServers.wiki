# Auto-Open From The Menu Bar: Solved

**Status: solved 2026-07-26.** Branch `pending-start-rows`. The code was never wrong; the preference really was off. What made it look like a code bug was a second, stale copy of the preference value keeping one path alive. Kept as a case study because the diagnosis method (and the Raycast behavior it uncovered) will be useful again; the durable lesson lives in [Raycast Quirks](Raycast-Quirks), "Moving a preference between scopes".

## The symptom, as reported

With **After Start → open its URL automatically** believed to be on:

| How the server is started | Browser tab opens? |
| --- | --- |
| Dashboard `⌘N` → picker → recent | Yes |
| Menu bar → Start section → project | No |

Four causes were ruled out by experiment across two sessions (menu bar wiring, `/usr/bin/open -g`, silent subprocess failure, the preference being passed wrongly through the launch context). All of that ruling-out was sound. The trap was the premise: the preference was not on.

## The actual cause

`b1ffb46` (2026-07-07) moved `autoOpenInBrowser` from the Start command's preferences to extension level, keeping the name. Raycast stores preference values per scope, so the move created a fresh extension-level slot at its default, unchecked, and orphaned the old command-scoped value (checked) in storage. From that day there were two stored values:

- **Extension slot: false.** Read by the menu bar, and (after 2026-07-26) by the dashboard. This is the checkbox visible in settings.
- **Orphaned Start-command slot: true.** No longer defined in the manifest, but still returned by `getPreferenceValues` inside the Start command, shadowing the extension slot there.

That split produced the exact symptom table. `⌘N` starts went through `start.tsx`, which read the shadowed `true` and passed it along in `SpawnRequest`; menu bar starts read the extension slot's `false`. When `cac5c66` (2026-07-26) removed `autoOpen` from `SpawnRequest` and had the dashboard read the preference itself, both paths converged on the extension slot; that silently broke the `⌘N` path too, but only the menu bar path was re-tested that night, so it read as "symptom unchanged".

## The proof

Instrumentation (2026-07-26, since stripped) logged the watch effect's inputs and the Start command's own preference read, teed to a file. With the extension-level checkbox unchecked:

- Both a menu bar start and a `⌘N` start reached the resolved branch with a correctly matched URL and `autoOpen: false`. No cwd mismatch, no skipped effect; the open was correctly not attempted.
- In the same minute, `start.tsx` logged `autoOpen: true`. The orphaned command-scoped value still shadows the extension slot inside the Start command.

Checking the checkbox made both paths open tabs. Cause A from the original candidate list, with the mechanism being scope-move shadowing rather than launch-type scoping.

## Consequences and residue

- **Store users were reset too.** Anyone who had the setting on before the 2026-07-09 release has it off now. Raycast has no API to migrate a stored preference value; the 2026-07-09 changelog carried a re-enable note, and the next release's changelog repeats it since `cac5c66` also ends the stale value's accidental reprieve on the `⌘N` path.
- **`start.tsx` still reads the shadowed value** for its one-time discoverability hint. Harmless by construction: only users who once checked the old command-scoped box carry a stale `true`, and those users already know the preference exists, which is all the hint is for. Not worth code.
- **Never move a preference between scopes without renaming it** (or without accepting the reset and shadowing). Recorded in [Raycast Quirks](Raycast-Quirks).

## Related code

- `src/index.tsx`: `openAutomatically`, the watch effect, `autoOpen` read from prefs. The fallback from `openInBackground` to Raycast's `open()` added during the investigation stays; silent-failure swallowing is what hid the real state for weeks.
- `src/start.tsx`: reads the (possibly shadowed) preference for the one-time hint only.
- `src/menubar.tsx`: `launchRecent`, no longer carries any auto-open state.

See also [Spawn Flow](Spawn-Flow) for why auto-open opens in the background at all.
