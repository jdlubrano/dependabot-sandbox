# dependabot-sandbox

This repo tests how Dependabot groups security updates across multiple
bundler directories. The goal is one PR per vulnerable gem that updates every
directory at once.

The repo has two bundles, `/` and `/engine`. Both lock the same vulnerable
gems:

- `rack` 2.2.3
- `addressable` 2.7.0

The Gemfiles allow the fixed versions (`~> 2.2` and `~> 2.7`), so each fix
only needs a lockfile change.

## Running the test

1. Push this repo to GitHub.
2. Under **Settings → Advanced Security**, enable the dependency graph,
   Dependabot alerts and Dependabot security updates. Leave
   "Grouped security updates" off; the `dependabot.yml` groups apply either
   way.
3. Wait for the alerts and then the security update PRs. This usually takes a
   few minutes.

## Run 1: `security-bundle` without `group-by`

`.github/dependabot.yml` starts with a `security-bundle` group that has no
`group-by`.

| PRs opened | Meaning | Next step |
|--|--|--|
| One for `rack` and one for `addressable`, each changing both lockfiles | The group spans directories, and security jobs run once per alert | Done |
| One PR changing both gems in both lockfiles | The group spans directories and combines every vulnerable gem | Run 2 |
| One PR per gem per directory | The group was not applied | Check the setup |

## Run 2: `security-bundle` with `group-by`

Add `group-by: "dependency-name"` to `security-bundle`, then re-run. GitHub
documents `group-by` as version-updates only.

| PRs opened | Meaning |
|--|--|
| One for `rack` and one for `addressable`, each changing both lockfiles | `group-by` works for security updates |
| One PR changing both gems in both lockfiles | `group-by` was ignored |
| A config error on the Dependabot tab | `group-by` is rejected for security groups |

Each job's log is under **Insights → Dependency graph → Dependabot → Recent
update jobs**. Search it for `security-bundle`. When `group-by` takes effect,
the log shows a separate subgroup for each gem.

## Re-running

- If a job failed, click **Try again** on the alert.
- If the PRs were created, close them, delete their branches, then push a
  commit that changes the lockfiles again. You can also turn Dependabot
  security updates off and back on.
