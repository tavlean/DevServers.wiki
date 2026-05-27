# Raycast Quirks

Behaviors of Raycast itself that bit us. Each entry has a workaround and a "future scope" note for when Raycast may make it unnecessary.

## `launchCommand` flashes through root search

Cross-command navigation tears down the current view stack before mounting the new one. There's a single frame where Raycast's root search is what's drawn. Affects most extensions that chain commands.

▸ *Workarounds tried that didn't help*: defensive `setTimeout(0)` delay before `launchCommand`.
▸ *Alternative*: `open("raycast://extensions/<author>/<extension>/<command>")` — different navigation primitive (OS URL handler). May have different transition. Doesn't carry `launchContext`, so you'd need a `LocalStorage` transient queue.

▸ *Future scope*: retest after Raycast 2 stabilizes. They're rewriting the navigation layer; this paper cut often gets cleaned up alongside such work.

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

## `useEffect` deps that look stable often aren't

Destructured props create new identities every render. An effect with such a value as a dep re-fires on every render and its cleanup tears down whatever the effect set up. We hit this badly with the early rapid-poll — toast spun forever because the interval kept getting cleaned up.

Workarounds:
- Capture once with `useRef(props.x)` and read `.current`.
- Or use a `useRef(false)` "already fired" guard with empty deps.

## Toast mutations require the creating command alive

`toast.title = "..."; toast.style = ...` after `await showToast(...)` updates the visible toast — but only while the command that *created* the toast is still alive. Once that command exits, the toast persists but external mutations don't propagate. Same for `Toast.primaryAction.onAction` callbacks.

This is why the "Starting…" toast had to move from the launcher to the dashboard (see [Spawn Flow](Spawn-Flow)).

## StrictMode double-invokes effects in dev

Any state-bearing initial setup needs a `useRef(false)` "already fired" guard to handle React's double-invoke. Used in the Finder probe, spawn flow, recents migration trigger.

▸ *Future scope*: irrelevant once StrictMode behavior stabilizes (production already only invokes once).

## `Icon` enum is documented sparsely

There's no canonical list of `Icon.*` values in the published API docs. Some intuitive names don't exist (`Icon.FolderOpen` is not a thing — use `Icon.NewFolder` or `Icon.Folder`).

When stuck, grep `node_modules/@raycast/api/types/index.d.ts`.

▸ *Future scope*: if Raycast adds an icon gallery to the docs, this stops being a quirk.
