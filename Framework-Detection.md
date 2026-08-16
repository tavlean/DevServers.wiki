# Framework Detection

How a project's framework/tool tag is derived and styled. Two **different** detection paths feed one shared display layer (`src/tool-display.ts`).

## The two detection paths, and why

| Path | Input | Where | Used by |
|---|---|---|---|
| `detectTool(command, cwd)` | the **running process's command line** | `src/servers.ts` | dashboard |
| `guessFramework(cwd)` | the project's **`package.json` dependencies** | `src/start.tsx` | Start picker |

This duplication is deliberate, and it's the first thing a contributor will question:

- The **dashboard** has a live process to inspect. The command line is ground truth for what's *actually running*: e.g. `node_modules/.bin/vite`, or `node node_modules/serve/build/main.js`. So `detectTool` reads the command.
- The **Start picker** shows *stopped* projects. There's no process to inspect, so the only signal available is what the project declares in `package.json`. So `guessFramework` reads dependencies.

They can disagree (a project may depend on Vite but be running something else), and that's fine: the tag is **cosmetic**. For a running server, process inspection is the source of truth; for a stopped project, the dependency guess is a best-effort hint. Don't try to unify them; they have genuinely different inputs.

## `detectTool` algorithm (dashboard)

1. Prefer explicit special cases that do not naturally live under `node_modules`, currently Shopify CLI dev commands. See [Shopify Integration](Shopify-Integration).
2. Prefer the `node_modules/.bin/<name>` binary name (e.g. `vite`, `next`).
3. Else the package name from `node_modules/<pkg>/…`: catches `node node_modules/serve/build/main.js` (→ `serve`) and scoped packages (`@vitejs/…`).
4. Else a known server from outside the JS world, from the `FOREIGN_SERVERS` table in `servers.ts` (`detectForeignTool`): Python's `http.server`, Flask, Django (`manage.py runserver`), uvicorn, gunicorn, FastAPI, MkDocs, Streamlit; Rails, Puma, Rack, Jekyll, WEBrick; `php -S`, Laravel (`artisan serve`), Symfony; Deno; Hugo, Zola, Caddy, miniserve, Trunk, Air; and the `go run` / `cargo run` / `dotnet run` launchers.
5. Else a compiled artifact by path (`compiledArtifactTool`): the go-build cache → `go`, `target/debug|release/` → `rust`, `bin/Debug|Release/*.dll` → `dotnet`.
6. Else the runtime itself: a bare script under an interpreter is `node`, `bun`, `python`, `ruby`, `php`.

The **runtime** is a separate field (`detectRuntime`, type `Runtime` in `types.ts`): what the listening process actually is, read off its executable, or off the tool table for wrappers (`bundle exec rails s` is Ruby, `uv run uvicorn` is Python). The dashboard shows it as a small badge next to the tool tag only when it says something the tag does not: `http.server` gets a `Python` badge, `rails` gets none because Puma/Rails are Ruby by definition and the tag `go` on a Go binary would just repeat itself; plain Node is the default and never badged.

### What counts as a candidate, and why the line is where it is

Only candidates are joined against the listener table, so this is the rule that decides what the extension is willing to call a dev server (`isCandidate`). Anything out of `node_modules`, any Bun process, a Shopify dev command, a `FOREIGN_SERVERS` match, a compiled artifact, or a **project script**: an interpreter (`node`, `python`, `ruby`, `php`) running a source file that is a relative path or an absolute path outside the system prefixes (`/usr`, `/opt`, `/System`, `/Library`, `~/Library`, `/Applications`, `/nix`) and outside any dot-directory (`~/.vscode/extensions/…/server.py`, `~/.local/…`). The tool table itself is shape-matched (`flask run` yes, `flask shell` no; `rails s` yes, `rails console` no), on the same principle as the Shopify detector: a name a user picked, not any process whose path contains it. The serve verb is looked for in the next few tokens after the tool name, not only the very next one, so the flag-first forms (`flask --app hello run`, `rails --environment=development server`, `mkdocs -f docs/mkdocs.yml serve`) match too.

`isCandidate` runs over the whole `ps -A` table on every poll, before any per-pid cache, so it gates the cascade on the executable basename first: only interpreters, the wrappers, the table's tool names, and compiled-artifact paths get tokenized at all. Measured at ~0.6ms per pass over ~800 processes.

Two things are deliberately never candidates: a bare script working out of `/` (launchd starts everything there; `sudo python -m http.server 80` run from `/` is a named tool and keeps its row), and everything that merely listens: Homebrew services, Docker, Ollama, language servers. The list is "what somebody started to serve a project", not "what is bound to a port" (added 2026-08-16).

A third rule looks at the **working directory** and applies to every detection kind, node_modules included (`isToolOwnedCwd`, checked before the git pass): a cwd whose first segment under home is a dot-directory (`~/.codex/visualizations/…/<uuid>`, where Codex serves its visualizations from; `~/.cursor`, `~/.vscode`, `~/.cache`, `~/.local`), or `~/Library`, or a system prefix, belongs to an application, not a project, and is never a row. Without this, Codex's servers surfaced as projects named after a UUID, and an editor extension's bundled Vite would have too. Only the first segment under home counts, so `~/dev/app/.worktrees/feature` stays a project (added 2026-08-17).

Puma and gunicorn rewrite their process title (`puma: cluster worker 0: 1234 [app]`), so the table match tolerates a trailing colon on the name; what that means for restart is in [Spawn Primitives](Spawn-Primitives).

**SvelteKit special case:** SvelteKit runs *under* Vite, so the binary is `vite`. When `vite` is detected and a `svelte.config.{js,ts}` exists in the cwd, the tool is promoted to `sveltekit`.

## `guessFramework` algorithm (picker)

Reads merged `dependencies` + `devDependencies` and returns the first match in a priority order (next → @sveltejs/kit → svelte → astro → nuxt → remix → gatsby → vite → webpack → parcel → turbo → esbuild). Returns `undefined` when nothing matches, in which case the picker row shows a plain tinted folder.

Runs off the render path; see the cached-promise note in `src/start.tsx`. Reading up to 30 `package.json` files synchronously in a `useMemo` would block first paint, so detection happens inside a `useCachedPromise` keyed by the recents' cwds.

## Display layer (`tool-display.ts`)

The internal `tool` value is kept **lowercase** everywhere (grouping key, color lookup, dropdown filter value) and only stylized on the way to the UI. Two functions:

- `toolLabel(tool)`: maps the lowercase key to a display name (`sveltekit` → `SvelteKit`, `next` → `Next.js`). A few stay lowercase on purpose (`esbuild`, `http-server`) because that's the canonical brand/package spelling. Anything not in the map renders as-is.
- `toolColor(tool)`: returns a Raycast `Color` from the named palette, **or** a theme-adaptive `{ light, dark }` hex pair for the cases where the named palette doesn't work.

### Why hex color overrides exist

Raycast's named palette (`Color.Purple`, `Color.Yellow`, …) renders too muddy or too low-contrast against the translucent tag background in some themes, most visibly on **selected rows in dark mode**. The overrides fix the few offenders:

- **Purples** (Vite, Astro, Gatsby): deepened in light mode for readable contrast.
- **Yellows** (Parcel, esbuild, Bun): `Color.Yellow` is too pale in light mode, so a deeper amber there; a warm yellow in dark mode where it reads fine.
- **Next**: Tailwind gray-900/gray-100 (a blue-tinted gray, not neutral).

Everything else falls through to the named palette, which works fine. When adding a new tool, start with a named `Color`; only add a hex override if it actually looks bad in one of the themes.

## Adding a new tool

1. Teach detection: add the binary/package name to `detectTool`'s expectations (usually automatic, since it reads whatever `node_modules` name is running) and add the dependency to `guessFramework`'s priority list if you want it tagged in the picker too.
2. Add a `toolLabel` entry if the lowercase key isn't already a nice display name.
3. Add a `toolColor` entry: named `Color` first, hex override only if needed.
4. If it's also a *dev-script* tool the Start command should recognize, that's a separate list; see [Script Picker](Script-Picker).

If the tool is commonly launched as a global CLI outside `node_modules`, add it to `FOREIGN_SERVERS` with the argument shape that means "serve" (or `null` if any invocation serves). The Shopify path is the older example of the same principle: it accepts only `shopify theme dev`, `shopify app dev`, and `shopify hydrogen dev`, not every process whose path happens to contain `shopify`.
