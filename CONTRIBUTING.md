# Contributing

This guide covers every `canikwe` repo that doesn't have its own `CONTRIBUTING.md`.

## Branches

| Branch | Role |
|---|---|
| `staging` | Default branch. All changes merge here first. Deploys to the staging environment. |
| `main` | Production. Deploys to the production environment. |

Never push to `staging` or `main` directly. Every change goes through a PR, and CI has to pass before it can merge.

> **Repos without a `staging` branch** haven't moved to this flow yet. In those, read `main` wherever this guide says `staging`, and skip **Releasing**: merging into `main` is the release.

## Making a change

1. Branch off `staging`. Name the branch after the ticket it's for: where the ticket lives, its ID, then a few words in kebab-case.

   | Ticket is in | Branch name |
   |---|---|
   | GitHub Issues | `issue-42-backmerge-flow` |
   | Jira | `MB-12-backmerge-flow` (the ticket key: project + number) |

   ```bash
   git fetch origin
   git switch -c issue-42-backmerge-flow origin/staging
   ```
2. Open a PR into `staging`. The PR template asks for the issue, what changed (including any breaking change), why, and how you tested it.
3. Merge once CI passes. Squash is fine here.

## Releasing

1. Open a PR from `staging` into `main`.
2. Merge it with **Create a merge commit**, not squash or rebase. Squash and rebase create commits `staging` doesn't have, and the two branches drift apart.
3. After the merge, an automatic backmerge brings `staging` up to date with `main`. If it can't, it opens an issue in the repo. See [github-config](https://github.com/canikwe/github-config#when-a-backmerge-fails) for how to fix it.
