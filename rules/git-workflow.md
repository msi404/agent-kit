<!-- Adjust the base branch (`develop`), ticket-key format and PR target to your project. -->

# Git workflow

## 1. Never work on `develop`

`develop` is the shared integration branch. Changes reach it **only by a
merged pull request**. Every piece of work — a feature, a fix, a chore, docs —
starts on its own branch, before the first file is edited.

- Never commit to `develop` and never push to it.
- Never edit files while `develop` (or `main`, or any release branch) is checked
  out. Check the current branch at the start of every task.
- If work was started on `develop` by mistake, move it before going on:
  `git switch -c <type>/<branch-name>` carries the uncommitted changes to the
  new branch and leaves `develop` untouched.

## 2. Branch from an up-to-date `develop`

```bash
git switch develop
git pull --ff-only origin develop
git switch -c <type>/<branch-name>
```

## 3. Branch names

`<type>/<ticket>-<short-kebab-summary>`, all lowercase. Include the Jira key
when there is one; leave it out when there is none.

| Type       | Use for                                          | Example                                     |
| ---------- | ------------------------------------------------ | ------------------------------------------- |
| `feature/` | New behaviour or a story's task                  | `feature/abc-101-order-filters-tab`       |
| `fix/`     | A bug, including a QA-reported one               | `fix/abc-102-order-read-only-view`         |
| `chore/`   | Tooling, rules, dependencies, cleanup, no new UI | `chore/agents-update-rules`               |

One branch per ticket. Don't mix unrelated work into a branch to save a PR.

## 4. Commits and pull requests

- Commit messages follow Conventional Commits, with the Jira key at the end:
  `fix(orders): add the read-only view window (ABC-102)`.
- Open the pull request **into `develop`**. Don't merge your own pull request.
- Commit, push and open pull requests only when the user asks.

## 5. Review checklist

- [ ] The current branch is not `develop`, `main` or a release branch.
- [ ] The branch name has a type prefix and, when there is one, the Jira key.
- [ ] The pull request targets `develop`.
