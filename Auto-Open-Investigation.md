# Auto-Open From The Menu Bar: Open Investigation

**Status: unsolved as of 2026-07-26.** Branch `pending-start-rows`. Everything below was established by direct testing on the reporter's machine during one long session. Read this before touching auto-open again; four plausible causes have already been ruled out by experiment, and re-testing them wastes the session.

## The symptom

With the extension preference **After Start → open its URL automatically** switched on:

| How the server is started | Browser tab opens? |
| --- | --- |
| Dashboard `⌘N` → picker → recent | **Yes** |
| Menu bar → Start section → project | **No** |

Same projects, either way. Reproduced on Explan, Frisp and Caped, repeatedly. The menu bar start is otherwise completely healthy: the dashboard opens, the pending row appears, the server binds, the row resolves into a real server row. Only the tab is missing. Pressing `↵` on the resulting row opens the browser normally, so nothing is wrong with the URL or the browser.

This has been reported before and "fixed" once already, in `b1ffb46` (2026-07-07), which was a real bug and a correct fix. It did not fix this.

## Ruled out by experiment (do not re-test)

1. **The menu bar's wiring.** Traced end to end. `launchRecent` passed the preference correctly, and `b1ffb46` had already promoted `autoOpenInBrowser` to extension level so the menu bar could read it. No defect found by reading.
2. **`/usr/bin/open -g` being broken or blocked.** Run directly from a shell, and again through `execFile` exactly as `openInBackground` calls it. Both returned cleanly and both put a real tab in the reporter's browser, confirmed visually. The subprocess works.
3. **The subprocess failing silently.** A fallback to Raycast's `open()` was added for the case where `openInBackground` rejects. The symptom did not change, which means **the open is never attempted at all** — control is not reaching the call.
4. **The preference being passed wrongly through the launch context.** `autoOpen` was carried in `SpawnRequest` by every caller, making a second source of truth. It has been **removed entirely**; the dashboard now reads `prefs.autoOpenInBrowser` itself in `src/index.tsx`. The symptom did not change.

Point 4 is the important one, and it sharpens the problem considerably. The dashboard now runs the *same code reading the same preference* on both paths. That leaves very little room.

## What that implies

The auto-open branch lives in the watch effect in `src/index.tsx`:

```ts
if (remaining.size > 0) return;      // <-- suspect
...
if (autoOpen) {                       // <-- suspect
  for (const cwd of expecting.keys()) {
    const s = servers.find((x) => x.cwd === cwd);   // <-- suspect
    if (s) openAutomatically(s.url);
  }
}
```

Three candidates remain, in rough order of likelihood:

- **A. `getPreferenceValues` returns a different value depending on how the command was launched.** Would be surprising, and would mean `autoOpen` is false on the menu bar path only. Cheapest to test, so test it first.
- **B. The effect returns early at `remaining.size > 0`, i.e. cwd string mismatch.** The menu bar's target cwd comes from the recents store (`recent.cwd`), while the Start command's comes from `findProjectRoot`, which returns `canonicalCwd(...)`. **These are not obviously the same string.** The menu bar itself compares recents to servers through `canonicalCwd()` (`src/menubar.tsx`, `runningCwds`), which is evidence that raw `recent.cwd` is not trusted to match.
  - The argument against B is that a mismatch should also stop the pending row resolving, and the row does resolve. But `resolvingServer` and the watch effect are separate comparisons, and nobody has actually watched the toast on a menu bar start to see whether it reaches "is running". **Check the toast before dismissing B.**
- **C. The effect never runs its body on this path at all**, e.g. the spawn state is already `done` by the time the servers array updates.

## Instrumentation plan for the next session

Add these temporarily, run `npm run dev`, start one project from the menu bar and one via `⌘N`, and diff the two transcripts. Remove before committing.

In `src/index.tsx`, at the top of the watch effect:

```ts
console.log("[ao] effect", {
  phase: spawnState.phase,
  autoOpen,
  expecting: spawnState.phase === "spawning" ? [...spawnState.expecting.keys()] : null,
  serverCwds: servers.map((s) => s.cwd),
});
```

Immediately before `if (autoOpen)`:

```ts
console.log("[ao] resolved", { autoOpen, willOpen: [...expecting.keys()].map((cwd) => servers.find((x) => x.cwd === cwd)?.url ?? "NO MATCH") });
```

And inside `openAutomatically`, log entry, success, and the caught error separately. **The current code swallows both failures**, which is what hid this for so long.

What the transcripts tell you:

- `autoOpen: false` on the menu bar path only → cause A. Look at how Raycast scopes preference values per command, and consider whether the old command-scoped `autoOpenInBrowser` value from before `b1ffb46` is still shadowing the extension-level one.
- `"NO MATCH"`, or the first log firing repeatedly with a non-empty `expecting` → cause B. Compare the two cwd strings byte for byte; expect a trailing slash, a `/private` prefix, or a symlink difference. Fix by canonicalising the target cwd at the point the spawn request is built, not by loosening the comparison.
- The first log never firing with `phase: "spawning"` → cause C.

## Related code

- `src/index.tsx` — `openAutomatically`, the watch effect, `autoOpen` read from prefs.
- `src/servers.ts` — `openInBackground` (`/usr/bin/open -g`), `canonicalCwd`.
- `src/menubar.tsx` — `launchRecent`, and the `canonicalCwd` comparisons around `runningCwds`.
- `src/start.tsx` — `launchSpawn`, which still reads the preference for the one-time hint only.

See also [Spawn Flow](Spawn-Flow) for why auto-open opens in the background at all.
