How a release goes from `main` to the Raycast Store. Run it in this order; nothing here needs Tavlean until the PR is merged, and nothing waits on a confirmation prompt.

## 1. Before publishing

- Everything is committed on the branch being published (usually `main`), and `npm run lint` and `npm run build` pass.
- The top `CHANGELOG.md` section is the new release, headed `## [Title] - {PR_MERGE_DATE}`. Raycast stamps the date when the PR merges.
- The fork is level with upstream. If it is behind and upstream changed a workflow file, publishing fails at "getting fork" with a 422 about the `workflow` scope. Check, and sync when behind:

```bash
gh api repos/tavlean/raycast-extensions/compare/raycast:main...tavlean:main --jq .behind_by
```

```bash
gh repo sync tavlean/raycast-extensions
```

`gh repo sync` needs no extra scope. Never run `gh auth refresh`: it opens a browser flow and hangs.

## 2. Publish

```bash
npx --yes @raycast/api@latest publish
```

- Use this rather than `npm run publish`. The script runs `npx @raycast/api@latest publish`, and when a new `@raycast/api` version is out, npx stops at "Ok to proceed? (y)". `--yes` skips that.
- Run it as a background shell command and wait for it to exit. It is slow (it clones the `raycast/extensions` monorepo, several minutes) and its output is buffered, so an empty log is not a hang. Not in a terminal-panel tab: that tool can only be allowed wholesale, so it asks Tavlean every time, while the shell commands in this page have allow rules in the project's `.claude/settings.local.json`.
- It opens a pull request on `raycast/extensions` from the fork and prints its URL.

## 3. Edit the PR description

Replace the generated description with:

- `## Description`: one bullet per user-visible change, written for someone using the extension, not for a code reviewer. Lead with a bold sentence saying what changed, then a sentence or two on why it matters or what it fixes. Small items get a plain bullet. Draw from the new CHANGELOG section, expanded where a reviewer needs the context.
- `## Checklist`: keep Raycast's five checklist items, all ticked.

No attribution lines. Plain language, no em dashes; it is signed Tavlean and must not read as AI-written.

```bash
gh pr edit <number> --repo raycast/extensions --body-file <file>
```

## 4. Greptile

Greptile reviews the PR on its own, usually within ten minutes. Turn on Auto-fix for the PR in the app's PR bar so the session is woken by Greptile's comments; the app only lets Tavlean switch it on, because the publish tool opened the PR rather than the session. Judge by Greptile's check run (not the review count), then read its summary and inline comments.

- Judge each finding against the code. Fix what is real, commit to `main` with a `fix(review): ...` message, and run `npx --yes @raycast/api@latest publish` again: it pushes the new commits to the same PR.
- For a finding that is wrong, reply on its thread explaining why, rather than writing worse code to quiet it. Do not resolve threads through the API without Tavlean's say-so.
- Repeat until Greptile has nothing real left (it scored 5/5 on the last release).

## 5. Ready for review

```bash
gh pr ready <number> --repo raycast/extensions
```

That hands it to a Raycast reviewer. Answer their comments the same way as Greptile's.

## 6. After the merge

Raycast stamps the merge date into `CHANGELOG.md` upstream. Bring it back down before starting the next release, or the next publish conflicts on the changelog:

```bash
npx --yes @raycast/api@latest pull-contributions
```

This is the `/pull-contributions` command, which also holds back any newer unreleased changelog section while it runs. It is slow for the same reason as publishing, and it fails the same way when the fork is behind, so check the fork first.
