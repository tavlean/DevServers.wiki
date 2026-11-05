DevServers wiki: non-obvious decisions only.

Each page covers one thing. Load the page you need; skip the rest.

## Architecture
- **[Spawn Flow](Spawn-Flow)**: why the dashboard owns the entire spawn lifecycle, the state machine, where the toast lives, Start-vs-Restart detection, and installing missing dependencies before a start.
- **[Menu Bar](Menu-Bar)**: the unload-per-run lifecycle, snapshot cache, poke pattern, and why starts route through the dashboard.
- **[Start at Login](Start-at-Login)**: why the menu bar starts marked projects after a boot, once-per-boot detection, and where marked projects show.
- **[Paths](Paths)**: every user-supplied path must be canonicalized.
- **[Process Detection](Process-Detection)**: how we know what's running; cross-platform port plan.

## Implementation
- **[Spawn Primitives](Spawn-Primitives)**: `zsh -ilc`, detached spawn, SIGKILL, kill-then-spawn order, argv-not-interpolation.
- **[Script Picker](Script-Picker)**: how `pickDevScript` decides which script to run.
- **[Framework Detection](Framework-Detection)**: two detection paths (live process vs `package.json`) and the tag label/color styling.
- **[Favicons](Favicons)**: detection order, CORS/data-URI inlining, the two-tier (port + cwd) cache.
- **[Recents](Recents)**: LocalStorage layer, write points, favicon caching, passive migration.
- **[Shopify Integration](Shopify-Integration)**: running-server detection, theme and app start support, the 9292 port fallback, and Shopify-specific follow-ups.

## Things to know
- **[Raycast Quirks](Raycast-Quirks)**: bugs and gotchas in Raycast itself, with workarounds.
- **[Portless](Portless)**: custom domain integration, and why a wrapped dev script needs the proxy already running.
- **[UI Conventions](UI-Conventions)**: shortcuts, panel ordering.
- **[Publishing](Publishing)**: fork sync, publish, PR description, Greptile, ready for review, pulling the merge date back.

## History
- **[Cleanups](Cleanups)**: code we deleted and why. Find a removed helper here before re-implementing it.
- **[Roadmap](Roadmap)**: what's planned next.
