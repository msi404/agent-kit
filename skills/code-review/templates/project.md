# Code review — project profile: <PROJECT NAME>

The `code-review` agent reads this file first. Fill in every section; delete
the guidance in _italics_ as you go. Copy it to `.agents/code-review/project.md`.

## 1. Stack and scope

- _Framework, router, data library, forms, styling, linter, test runner._
- **Base branch:** `main` _(the branch reviews diff against)_
- **UI direction:** _"RTL by default" — the RTL section applies — or
  "LTR only" — the agent skips the RTL section._
- **Never review:** _generated files, e.g. `src/routeTree.gen.ts`._

## 2. Rule files — read all, cite by file and section

_Point at the project's own rule files if it has them; otherwise use the
baselines bundled with this package and edit them to fit._

| File | What it rules |
| --- | --- |
| `.agents/code-review/rules/structure.md` | The structure and naming standard |
| `.agents/code-review/rules/naming.md` | Naming, **value sets — never bare literals** |
| `.agents/code-review/rules/rtl.md` | RTL _(remove for an LTR-only app)_ |
| `.agents/code-review/rules/data-fetching.md` | API → query hooks → page hook |
| `.agents/code-review/rules/test-ids.md` | Query priority and `data-testid` naming |
| _`CLAUDE.md` / `CONTRIBUTING.md`_ | _The project's own hard rules_ |

## 3. Where the code is

| Path | Contents |
| --- | --- |
| _`src/features/<feature>/`_ | _features and their pages_ |
| _`src/routes/`_ | _route files_ |
| _`src/shared/` or `src/components/` …_ | _global code_ |
| _`…/query-keys.ts`_ | _the query-key factory_ |
| _`…/form-input.tsx`_ | _the input wrapper that resolves `dir`, if any_ |
| _`…/openapi.json`_ | _the API spec, if any_ |

## 4. Deliberate departures from the standard — never report these

- _e.g. "`api/<domain>.api.ts` instead of `services/<domain>.service.ts`"._
- _e.g. framework-mandated file locations._
- _e.g. folders that are mid-migration: flag the old shape only in new files._

## 5. Hard rules and conventions

- _Rules that must never break (security, payload shapes, product rules)._
- _Translation: which languages every string must exist in._
- _File-size cap, if the linter has one._

## 6. Checks

```sh
# typecheck
# lint
# tests
# i18n validation (when a locale changed)
# build (when routing or bundling changed)
```
