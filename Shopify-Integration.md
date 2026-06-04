# Shopify Integration

Living notes for Shopify CLI dev-server support.

## Goal

Treat Shopify local development servers as first-class Dev Servers rows while preserving the extension's OS-driven detection model.

The dashboard should catch Shopify servers started from any terminal, package script, or tool. Start/restart support should grow in layers without making the generic Node/Bun path brittle.

## Supported now

Phase 1 adds running-server detection and display only.

- Detect global Shopify CLI dev processes that are not launched from `node_modules`.
- Recognize these commands:
  - `shopify theme dev`
  - `shopify app dev`
  - `shopify hydrogen dev`
- Show dedicated tool tags:
  - `shopify-theme` -> Shopify Theme
  - `shopify-app` -> Shopify App
  - `shopify-hydrogen` -> Hydrogen
- Keep the existing runtime tag behavior. Shopify CLI currently runs under Node, so the runtime remains `node`.

Implementation:

- `src/servers.ts`: `detectShopifyTool(command)` classifies Shopify CLI dev commands.
- `src/servers.ts`: `isCandidate` accepts Shopify CLI dev commands in addition to `node_modules` and bare Bun candidates.
- `src/tool-display.ts`: labels and colors for Shopify tags.

## Detection contract

Detection is intentionally command-line based, matching the existing dashboard model.

Positive examples:

```text
node /Users/me/.nvm/versions/node/v24/bin/shopify theme dev
shopify app dev --use-localhost
/opt/homebrew/bin/shopify hydrogen dev
```

Negative examples:

```text
shopify theme check
shopify theme language-server
/path/to/shopify-plugin
/path/to/shopify.theme-check-vscode/server.js
```

The detector should stay strict. A process merely containing the word `shopify` is not enough; it must be a Shopify CLI dev command.

## Planned phases

### Phase 2: Start/restart support

Add Shopify to the start pipeline without changing the dashboard UI.

- Add `shopify theme dev`, `shopify app dev`, and `shopify hydrogen dev` to the dev-script heuristic.
- Keep package scripts as the preferred path when `package.json` exists. This supports workflows like `concurrently ... shopify theme dev`.
- Add a project-root resolver for pure Shopify themes with no `package.json`.
- For pure themes, start with `shopify theme dev` from the theme root.
- Keep startup output in the existing per-project spawn log.
- Surface first-run auth/store issues through the existing timeout toast and log action.

### Phase 3: Shopify-specific actions

Use Shopify CLI output when the extension started the process.

- Parse and store the local preview URL when it differs from `localhost:PORT`.
- Parse the theme editor URL for `shopify theme dev`.
- Parse the shareable preview link for `shopify theme dev`.
- Add row actions such as Open Theme Editor and Copy Preview Link when the URLs are known.

### Phase 4: App and Hydrogen polish

Handle multi-port Shopify sessions more deliberately.

- `shopify app dev --use-localhost` uses a localhost proxy port by default and can be overridden with `--localhost-port`.
- `shopify app dev` can also involve app and extension child servers. If the dashboard gets noisy, group or prioritize Shopify-owned listeners.
- Hydrogen dev mirrors Oxygen/workerd behavior and may expose static assets on another localhost origin. Prefer the primary CLI dev URL when discoverable.

## Open questions

- Should pure Shopify theme starts prompt for `--store` if no previous store is configured, or should the spawn log remain the first-run setup surface?
- Should the extension ever run `shopify theme info --json`, or should it avoid extra CLI calls during polling?
- Should Shopify App and Hydrogen eventually get separate display colors, or is a shared Shopify green enough?

## References

- [Shopify CLI theme dev](https://shopify.dev/docs/api/shopify-cli/theme/theme-dev)
- [Shopify CLI for themes](https://shopify.dev/docs/storefronts/themes/tools/cli)
- [Theme architecture](https://shopify.dev/docs/storefronts/themes/architecture)
- [Shopify CLI app dev](https://shopify.dev/docs/api/shopify-cli/app/app-dev)
- [Local app networking options](https://shopify.dev/docs/apps/build/cli-for-apps/networking-options)
- [Hydrogen Oxygen runtime](https://shopify.dev/docs/storefronts/headless/hydrogen/deployments/oxygen-runtime)
- [Raycast List](https://developers.raycast.com/api-reference/user-interface/list)
- [Raycast best practices](https://developers.raycast.com/information/best-practices)
- [Raycast Toast](https://developers.raycast.com/api-reference/feedback/toast)
