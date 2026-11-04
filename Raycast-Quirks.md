# Raycast Quirks

Behaviors of Raycast itself that bit us. Each entry has a workaround and a "future scope" note for when Raycast may make it unnecessary.

## Raycast 2 crashes on fast-changing props ("Minified React error #185")

Raycast 2 renders an extension's view tree with React in its own web frontend. Changing a prop many times a second (our pending row swapped its icon every 45ms to fake a spinner) overruns that renderer's update-depth limit within seconds, and Raycast replaces the command's view with an error screen reading "Minified React error #185". The extension's own process is fine, so nothing shows in the extension's `dev.log`; the evidence is a `fault` line from `[window-main]` in `~/Library/Logs/com.raycast.macos/raycast-x-*.log`. Found and fixed 2026-11-04: reproduced 3 of 3, gone 0 of 4 once the icon stopped changing.

Rules: no timer-driven prop animation, at any rate. Show activity with `isLoading` on the `List`/`Detail` or with an animated `Toast`. Reproduce launches with a deeplink instead of clicking: `open "raycast://extensions/tavlean/dev-servers/index?launchType=userInitiated&context=<url-encoded JSON>"` carries a `launchContext`, so a menu bar start can be replayed exactly, then grep the log for `React error`.

▸ *Future scope*: if Raycast ships animated icons or a per-row loading state, use that, not frames.

## `launchCommand` flashes through root search

Cross-command navigation tears down the current view stack before mounting the new one. There's a single frame where Raycast's root search is what's drawn. Affects most extensions that chain commands.

▸ *Workarounds tried that didn't help*: defensive `setTimeout(0)` delay before `launchCommand`.
▸ *Alternative*: `open("raycast://extensions/<author>/<extension>/<command>")`, a different navigation primitive (OS URL handler). May have different transition. Doesn't carry `launchContext`, so you'd need a `LocalStorage` transient queue.

▸ *Future scope*: retest after Raycast 2 stabilizes. They're rewriting the navigation layer; this paper cut often gets cleaned up alongside such work.

## The SVG renderer drops `line`, `polyline`, and `polygon` elements

Raycast renders SVG assets without drawing `<line>`, `<polyline>`, or `<polygon>` elements at all; only `<path>` and `<rect>` (and fills generally) survive. Found 2026-08-01 by correlating which menu icons rendered against their element inventory: Copy Port (four lines) and Terminal (line + polyline) showed no icon whatsoever, the trash rendered without its lid (a line), which is what read as "a jar with a cork" through two icon swaps, and the restart arrows lost their polygon arrowheads and became a bare broken ring. The Nucleo app rendered the identical files correctly, which is what localized the gap to Raycast rather than the icon geometry.

Fix: every bundled glyph is authored with `<path>` elements only; lines become `M x1,y1 L x2,y2`, polylines chain `L` commands, polygons add `Z`. The conversion is attribute-preserving and mechanical, so future Nucleo exports need the same pass before shipping. Test a new asset by looking at it in the actual menu bar, not in an SVG viewer.

## Don't get clever with SVG asset markup — and beware the raster cache

Two hard-won rules from 2026-08-01, the day the icons vanished:

1. **Raycast (Beta 0.71) fails to render SVGs restructured as `width="320" height="320" viewBox="0 0 320 320"` with the 20-grid geometry inside `<g transform="scale(16)">`.** The attempt was a sharpness fix (rasterize big, downscale clean, like Arc's 1000×1000 menu bar SVG). After a full app restart the reworked files rendered as nothing at all, and every SVG in the app disappeared with them — data-URI favicons included — so one bad batch appears to poison the shared rasterizer, not just its own files. The likeliest culprit is the `transform` attribute, but it was not isolated; the whole shape was rolled back rather than burning more restarts on bisection. Assets stay in the exact hand-authored form that has always rendered: `viewBox="0 0 20 20"`, no `width`/`height`, no `transform`, explicit closing tags (`></path>`, never `/>`).

2. **Raycast caches rasterized assets and neither a rebuild nor a command refresh invalidates them; only a full app restart does.** The bad files above looked merely "unchanged" for hours because the menu was serving rasters of the previous generation. When testing icon changes, quit and relaunch Raycast before believing what the menu shows — in either direction.

## Menu close unloads a menu bar command mid-`onAction`

Clicking a `MenuBarExtra.Item` closes the menu, and closing the menu unloads the command (documented under Lifecycle on the menu-bar commands page). Async work inside `onAction` races that teardown. The budget is not simple wall-time: the observed rule (three field experiments, 2026-08-01) is that the command survives while it has **Raycast API work in flight** — a chain whose every step is an API call (`showHUD`, `launchCommand`, `updateCommandMetadata`) can run for multiple seconds, while a chain that starts with pure JavaScript timers dies at its first await. The kill handler proved both directions: HUD-first ran its whole multi-second tail; exit-wait-first never even showed the HUD. Practical rule: dispatch a Raycast API call in the click tick itself, and never lead with a timer or subprocess wait. Our menu bar Restart sent its SIGKILL synchronously (so the server died every time) and lost the respawn, which sat behind an exit-wait, a helper reap, and the spawn itself (found 2026-08-01, bit portless and plain projects identically).

**Holding `isLoading` does not fix this.** It was tried first and looked principled, but the documented isLoading contract ("run until isLoading goes false") covers root-search and interval launches; the click path's lifecycle section promises nothing, and empirically the restart kept dying with the busy flag held. `stayLoadedWhile` in `src/menubar.tsx` survives only as best-effort cover for cleanup tails nothing depends on (Kill's helper reap).

The real remedy: any click action whose work can exceed the grace window must delegate to a long-lived command. Restart sends the dashboard the same single-target `launchContext.spawn` payload the Start items use — the spawn flow already treats a running target as kill + respawn — with `confirmRestarts: false` so the flow skips the "already running" alert the click already answered. See [Menu Bar](Menu-Bar) and [Spawn Flow](Spawn-Flow).

## `EmptyView` is hidden while `isLoading=true`

Documented but easy to miss. Whenever `useCachedPromise` flips `isLoading=true` for a background revalidation, Raycast hides our custom `EmptyView` and falls back to its default "no results" placeholder. With aggressive polling this flickers visibly.

Workaround: a one-way `hasLoaded` latch.

```ts
const [hasLoaded, setHasLoaded] = useState(false);
useEffect(() => { if (!isLoading) setHasLoaded(true); }, [isLoading]);
const effectiveLoading = !hasLoaded && isLoading;
<List isLoading={effectiveLoading}>
```

After the first fetch, `<List>` always sees `isLoading={false}` regardless of background activity. Data still updates normally; only the loading *indicator* is suppressed.

▸ *Future scope*: if Raycast ever lets `EmptyView` stay visible during background revalidations, the latch can be removed.

## `useCachedPromise` produces a new array reference on every fetch

Even when the fetched data is content-identical to the previous fetch, `useCachedPromise` hands React a *new* array. Downstream `useMemo`/`useEffect` consumers with that array in their deps re-evaluate on every poll cycle. Aggressive polling (we run at 1s while expecting a spawned server) multiplies this into a flood of re-renders that produce identical output, and Raycast's dev runtime warns:

> Looks like the command is rendering a lot without any changes. This might indicate a rendering loop caused by a setState not being wrapped in a useEffect.

The warning is misleading (no setState-in-render is involved) but the underlying issue is real waste.

Workaround: wrap the fetcher to return the *previous* reference when content is unchanged. React's `Object.is` then bails out of the re-render entirely.

```ts
const fetchStable = useMemo(() => {
  let last: T[] = [];
  return async (): Promise<T[]> => {
    const next = await fetchRaw();
    if (sameContent(next, last)) return last;
    last = next;
    return next;
  };
}, []);

const { data } = useCachedPromise(fetchStable, [], { keepPreviousData: true });
```

`sameContent` is whatever shallow comparison makes sense for the data; for us it's `sameServers` in `src/index.tsx`, which compares **pid+port only**.

⚠️ **Don't put volatile/derived fields in the equality check.** A tempting "improvement" is to also compare `branch`, `url`, and `customUrls` so a portless alias attached to an already-running server shows up live. Don't: `customUrls`/`url` come from a `portless list` shell-out with a 3s timeout that intermittently misses, so the value flaps (alias present one poll, absent the next). Including it makes `sameServers` return false on the flap, defeats the dedupe, and churns re-renders. Keep the comparison on the stable identity (pid+port). The tradeoff (an alias attached mid-run isn't reflected until the PID changes) is fine in practice: aliases are set at server start.

Rule of thumb: the equality key should be the *stable identity* of each row, not every rendered field. Fields fed by a flaky external call are exactly the ones to leave out.

▸ *Note*: the more dangerous render-loop source here was never `sameServers` at all (see the next entry); it was fast-polling while a confirm dialog was open. Fixing the dedupe alone wouldn't have stopped that.

▸ *Future scope*: if `useCachedPromise` ever gains an `isEqual` option to skip identical updates, this wrapping goes away.

## Fast-polling while a modal is open looks like a render loop

`setInterval(revalidate, ms)` driving `useCachedPromise` toggles `isLoading` true→false on every tick. At a 5s cadence that's nothing, but the spawn flow once accelerated to **1s during the `confirming` phase**, and `confirming` blocks on a `confirmAlert` that can sit open indefinitely. Two `isLoading` renders per second of identical output is enough to trip Raycast's *"the command is rendering a lot without any changes"* warning, recurring for as long as the dialog is up.

Fix: only fast-poll during the phase that actually needs it (`spawning`, where we're watching for a freshly-spawned server to bind). Never fast-poll while waiting on user input or before anything has been spawned.

▸ *Lesson*: a high-frequency `revalidate` is a render-loop source on its own, independent of whether the fetched data changed. Scope fast polling to the exact window where new data is expected.

## `useEffect` deps that look stable often aren't

Destructured props create new identities every render. An effect with such a value as a dep re-fires on every render and its cleanup tears down whatever the effect set up. We hit this badly with the early rapid-poll: toast spun forever because the interval kept getting cleaned up.

Workarounds:
- Capture once with `useRef(props.x)` and read `.current`.
- Or use a `useRef(false)` "already fired" guard with empty deps.

## Toast mutations require the creating command alive

`toast.title = "..."; toast.style = ...` after `await showToast(...)` updates the visible toast, but only while the command that *created* the toast is still alive. Once that command exits, the toast persists but external mutations don't propagate. Same for `Toast.primaryAction.onAction` callbacks.

This is why the "Starting…" toast had to move from the launcher to the dashboard (see [Spawn Flow](Spawn-Flow)).

## StrictMode double-invokes effects in dev

Any state-bearing initial setup needs a `useRef(false)` "already fired" guard to handle React's double-invoke. Used in the Finder probe, spawn flow, recents migration trigger.

▸ *Future scope*: irrelevant once StrictMode behavior stabilizes (production already only invokes once).

## `Icon` enum is documented sparsely

There's no canonical list of `Icon.*` values in the published API docs. Some intuitive names don't exist (`Icon.FolderOpen` is not a thing; use `Icon.NewFolder` or `Icon.Folder`).

When stuck, grep `node_modules/@raycast/api/types/index.d.ts`.

▸ *Future scope*: if Raycast adds an icon gallery to the docs, this stops being a quirk.

## Moving a preference between scopes resets it, and the old value shadows

Preference values are stored per scope: an extension-level pref and a command-level pref with the same name are different storage slots. Two consequences when a manifest change moves a pref from a command to extension level (as `b1ffb46`, 2026-07-07, did to `autoOpenInBrowser`):

1. **Every user's value silently resets to the default.** The new extension-level slot starts empty; there is no API to migrate the old value into it.
2. **The orphaned command-scoped value keeps shadowing.** Inside the command that used to define the pref, `getPreferenceValues` still returns the old stored value for that name, overriding the extension-level slot. Other commands see the extension-level value. The same "one" preference then reads differently per command, which mimics much stranger bugs. This burned three sessions in the auto-open case ([Auto-Open Investigation](Auto-Open-Investigation)).

Workarounds: rename the pref when changing its scope (clean break, everyone re-sets it knowingly), or keep the name and put a "re-enable it once" note in the changelog, accepting the shadow in the pref's former command. There is no way to have the value carry over.

▸ *Future scope*: if Raycast ever migrates stored values on scope moves, or exposes a preferences write API, this entry is obsolete.

## Blank menu bar icon after a restart: Raycast's image worker, not us

Seen 2026-11-04 on Raycast 2.10.1, right after a macOS restart: the Dev Servers menu bar item was an empty gap, and every icon in its dropdown was missing too (rows indented with nothing beside them). The log (`~/Library/Logs/com.raycast.macos/raycast-x-*.log`) showed `Failed to render image with OffscreenCanvas` with `Image render worker timed out after 10000ms` during startup, then `The encoding operation (either encoded or decoding) failed` for every image after, PNG favicon data URIs included. Raycast renders menu bar images in a frontend worker; when that worker times out under boot load it stays broken for the rest of the launch. Nothing in the extension changed and the assets were intact.

Fix: quit and reopen Raycast. The launch before (same day, 20:04) and the one after had zero render failures, so it is intermittent. If it recurs at every boot, report it to Raycast with the log lines above; the extension cannot detect or work around a failed render.
