# Lessons log

Short dated notes from agents and humans. After each task, capture friction here when it is not fixed in the same PR (see [AGENTS.md](../AGENTS.md) Continuous self-improvement).

**Promotion rule:** Any lesson that comes up repeatedly gets promoted to a house rule, a script, or a CI check. Mark that entry `promoted` and point at the place it landed.

Status values: `open` | `fixed` | `promoted`

## Entries

### 2026-11-18 - changesets bumps package.json only, widget.json drifted

| | |
| --- | --- |
| **Lesson** | `changeset version` bumps package.json and CHANGELOG.md but knows nothing about widget.json, so the first version PR after the template gained a version check broke main (check-widget version mismatch). A hotfix bumped widget.json by hand, which fixed one release and left the next one broken the same way. |
| **Action** | Added scripts/sync-widget-version.mjs and wired it into the `changeset:version` script between `changeset version` and the lockfile refresh, plus tests/sync-widget-version.test.mjs. The sync replaces only the top-level version line, so widget.json formatting is untouched. |
| **Status** | `fixed` |

### 2026-10-10 - continuous self-improvement house rule

| | |
| --- | --- |
| **Lesson** | Without an explicit close-out step, agents finish the feature and skip recording friction, so the same CI and process footguns return on the next stack. |
| **Action** | Added AGENTS.md continuous self-improvement rule, this log, and a PR template **What did we learn?** section. |
| **Status** | `promoted` (AGENTS.md + PR template + this file) |

### 2026-10-09 - changesets/action v2 vs CLI v2

| | |
| --- | --- |
| **Lesson** | `changesets/action` v2 requires Changesets CLI v3. Pinning action v2 while `@changesets/cli` is still on v2 breaks `version-pr` on `main` after merge. |
| **Action** | Prefer keeping pins.json and the workflow SHA in lockstep with the installed CLI major; fixed on main via #14. |
| **Status** | `fixed` (#14 pinned v1 for CLI v2; upgraded to action v2 with CLI 3 in #13) |

### 2026-10-09 - first-interaction v3 input names

| | |
| --- | --- |
| **Lesson** | `actions/first-interaction` v3 expects snake_case inputs (`issue_message`, `pr_message`, `repo_token`). Kebab-case names fail the welcome workflow. `pull_request_target` runs the workflow file from the **base** branch, so a PR cannot green its own welcome check until main has the fix. |
| **Action** | Ship snake_case `welcome.yml` on the continuous-self-improvement PR (and/or main-ci-fixes #14) so the next merge to main cures it. |
| **Status** | `fixed` (#14 / #15) |

### 2026-10-10 - Dependabot vs changelog and changeset status

| | |
| --- | --- |
| **Lesson** | Dependabot PRs fail `guards` (`check:changelog --strict`) and `version-pr` (`changeset status --since=origin/main`) because they change packages without a CHANGELOG/changeset or `skip-changelog` label. |
| **Action** | Skip those steps when `github.actor == dependabot[bot]`, apply `skip-changelog` in `.github/dependabot.yml`, and skip the welcome job for `*[bot]` actors. |
| **Status** | `fixed` (this PR) |

### 2026-10-10 - skip-changelog label missing on fresh repos

| | |
| --- | --- |
| **Lesson** | `.github/labels.yml` declares `skip-changelog`, but the label is not present on GitHub until synced. Agents get 403 creating labels, so a workflow-only PR cannot rely on that label for `check:changelog`. |
| **Action** | Touch CHANGELOG.md (Unreleased) when the label is missing; prefer syncing labels from labels.yml (Sen) so Dependabot and agents can use `skip-changelog`. |
| **Status** | `open` |

### 2026-10-10 - changesets changelog path is relative to .changeset/

| | |
| --- | --- |
| **Lesson** | Custom `changelog` paths in `.changeset/config.json` resolve from the `.changeset/` directory. `./scripts/...` breaks on `changeset version` (CLI 2 and 3); use `../scripts/changeset-changelog.mjs`. CLI 3 is ESM-only but the existing `.mjs` adapter loads fine once the path is correct. |
| **Action** | Fix the path before merging `@changesets/cli` 3.x; verify with `npx changeset version --snapshot` (do not commit the snapshot). |
| **Status** | `fixed` (this PR) |

### 2026-10-10 - README AUTO stale after remote rename

| | |
| --- | --- |
| **Lesson** | After the GitHub remote name changed to `Template-LakeHouse-Widget`, `readme:check` failed until `npm run readme:gen` refreshed the AUTO Repository row. |
| **Action** | Run `readme:gen` in the same PR when guards fail on AUTO freshness after renames. |
| **Status** | `fixed` (this PR) |

### 2026-10-10 - Dependabot skip must use PR author

| | |
| --- | --- |
| **Lesson** | Skipping CI steps only when `github.actor == dependabot[bot]` fails after an agent merges `main` into the Dependabot branch: the synchronize event actor is the pusher, not Dependabot. |
| **Action** | Also skip when `github.event.pull_request.user.login == dependabot[bot]` (and mirror that in `check-changelog.mjs`). |
| **Status** | `fixed` (this PR) |


### 2026-12-17 - Dependabot action bumps do not sync pins.json

| | |
| --- | --- |
| **Lesson** | Dependabot github-actions PRs change workflow SHAs only. Merging the codeql-action 4.39.1 bumps (#29, #30, #31) without updating `.lakehouse/pins.json` left main failing `check:pins`, which blocked every later PR in guards and version-pr. CodeQL sub-actions (init, analyze, upload-sarif) also arrive as separate PRs, so a single one leaves the workflow on mixed versions and analyze fails. |
| **Action** | Aligned the codeql-action pin to the workflow SHA already on main (v4.39.1). Before merging any github-actions Dependabot PR, add a pins.json sync commit to its branch. CodeQL bumps need all sub-actions updated together, not one PR at a time. |
| **Status** | `fixed` (pins alignment PR); CodeQL grouping still `open` |

### 2026-12-19 - CodeQL sub-action bumps integrated in one PR

| | |
| --- | --- |
| **Lesson** | The codeql-action 4.39.3 bump arrived as three Dependabot PRs (init, analyze, upload-sarif). Each alone leaves mixed versions in the workflows and a pins.json mismatch, so none could merge singly. |
| **Action** | Integrated all three sub-actions plus the pins.json sync in one PR (TODO-10318, owner authorized the workflow edit). Future codeql-action bumps should be grouped or integrated the same way. |
| **Status** | `fixed` (this PR) |
