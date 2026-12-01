# Frontend code review

A read-only review workflow. [`code-review.md`](./code-review.md) is the
procedure; each project supplies a profile (`project.md`, started from
[`templates/project.md`](./templates/project.md)) that names its paths, rule
files and check commands.

A review compares the branch against its actual base and includes uncommitted
work unless the scope is narrowed. Each finding names the affected file, the
user-visible consequence, the rule or API contract it breaks, and a concrete
fix. The review itself changes nothing; a follow-up request to resolve findings
authorizes the fix and its regression tests.

## Install in a project

The workflow expects this layout:

```
.agents/code-review/
  code-review.md      the workflow
  project.md          this project's profile (from templates/project.md)
  rules/              baseline rules, from this kit's top-level rules/
```

Fill in `project.md`, then verify every path and command in it before treating
the profile as active. Where a project has its own canonical rules, the profile
points to them and they win over the baselines in `rules/`.
