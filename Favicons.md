# Favicons

How each row gets the project's real icon. Detection lives in `src/favicons.ts` (`detectFavicons`, `fetchFaviconDataUri`, `fetchWithTimeout`), a headless module the dashboard calls; persistence lives in `src/recents.ts` (`updateRecentFavicon`). See [Recents](Recents) for the storage layer.

**Every fetch is pinned to the dev server's own origin.** Icon candidates come out of the server's page HTML, which is untrusted input, and the fetched bytes are inlined straight into the Raycast UI, so an icon URL must never become an arbitrary outbound GET. A cross-origin absolute href (a CDN icon, say) is not a candidate at all; the conventional-path probes cover such pages. And because `fetch` follows redirects transparently, the response URL is checked after the fact, so an on-origin URL served from anywhere else is discarded unread. Strictness note: `localhost` and `127.0.0.1` are different origins under this rule, deliberately.

## Detection order

`detectFaviconUrl(port)` tries, in order:

1. `<link rel="icon">` in the page HTML at `http://localhost:PORT/`: the canonical declared icon (handles `rel="shortcut icon"`, `apple-touch-icon`, etc. via a substring match on `icon`).
2. `/favicon.ico`: the convention every framework starter ships with.
3. `undefined` → the caller renders a framework-tinted `Icon.Globe` instead (see [Framework Detection](Framework-Detection) for the tint color).

## Why inline as a data URI, not a URL

We fetch the bytes ourselves and hand Raycast a `data:` URI, and never give Raycast the `http://localhost:…` URL to load.

Some dev servers (notably **Astro**) don't set `Access-Control-Allow-Origin` on static assets, and Raycast's image loader refuses to render cross-origin images that lack it. Fetching the bytes in-extension sidesteps CORS entirely: by the time Raycast sees the icon it's an inline payload, not a network request.

- **SVG** → `data:image/svg+xml,<URL-encoded markup>`
- **Raster** (PNG/ICO/…) → `data:<mime>;base64,<base64>`

That SVG-vs-raster split mirrors what `@raycast/utils` does internally for its own SVG icons. `fetchFaviconDataUri` also guards on the `content-type` starting with `image/`, so an HTML 404 page served at `/favicon.ico` doesn't get rendered as a broken image.

## Hard 3s timeout

Every favicon fetch goes through `fetchWithTimeout`, which aborts after 3s via an `AbortController` and returns `null` on any failure. Favicon resolution must never stall a dashboard render; a slow or unresponsive dev server just falls back to the tinted globe.

## Two-tier cache

Favicons are cached in two different places, keyed differently on purpose:

| Where | Key | Mechanism | Why this key |
|---|---|---|---|
| Dashboard row | **port** | `useCachedPromise(detectFaviconUrl, [port], { keepPreviousData })` | A dashboard row *is* a live listener; the port is its natural identity, and `keepPreviousData` stops the icon flashing to a placeholder every refresh. |
| Recents entry | **cwd** | `updateRecentFavicon(cwd, uri)` writes onto the recents store | Recents are *stopped* projects with no port. The picker shows them by cwd, so the persisted icon must be keyed by cwd to survive across restarts on different ports. |

The dashboard is the only writer of the persisted copy: whenever it resolves a favicon for a running server, it mirrors it onto that project's recents entry, so the [Start picker](Recents) can show real icons even for stopped projects.

## Persisted-favicon size cap

`updateRecentFavicon` skips any data URI larger than `MAX_FAVICON_BYTES` (48 KB, sized to admit a typical 180×180 apple-touch-icon PNG). A multi-resolution `.ico` can run 50–100 KB; cached across 30 recents that's a few MB of `LocalStorage` for purely cosmetic icons. Oversized projects fall back to the framework-tinted folder **in the picker only**; the live dashboard always renders the real favicon regardless of size, since it isn't reading from the capped store.

`updateRecentFavicon` also short-circuits when the stored value is unchanged, so it's cheap to call on every dashboard render.

## Dominant-color tint for surfaces that can't render the SVG

`svgFaviconTint(dataUri)` (added 2026-08-01) extracts a single brand color from a cached SVG favicon, for the menu bar's fallback glyphs: exactly the projects whose favicon is SVG-only are the ones the menu bar cannot show as an image, so the SVG's color stands in for it. See the menu bar's [fallback-tint decision](Menu-Bar).

The extraction is textual, not rendered: it counts the colors painted by `fill`/`stroke`/`stop-color` (hex and `rgb()` forms) and returns the most frequent chromatic one, ties to the more saturated, as `#rrggbb`. Grays and near-black/white are excluded; they are usually detail strokes, and they would vanish against one menu theme or the other. A genuinely monochrome logo yields `undefined` and the caller keeps its framework-tint fallback. Named colors and `hsl()` are deliberately unsupported (rare in favicons, not worth the parser).

It runs in the menu bar at render time from the already-cached `favicon` field, memoized per recents change: no schema change, no extra persistence, and the dashboard is not involved.

## Future scope

- If even capped favicons grow concerning, move them to a separate `LocalStorage` key so the recents list itself stays small for fast reads (see [Recents](Recents)).
