# Naming Rules

## File Names — Always kebab-case

Every file in `src/` is **kebab-case**, regardless of what it exports. Same rule for `.ts`, `.tsx`, `.css`, `.json`, etc.

```
✓ nav-user.tsx
✓ orders-new-page.tsx
✓ order-status-badge.tsx
✓ use-debounce.ts
✓ format.ts
✓ api.ts

✗ NavUser.tsx
✗ OrdersNewPage.tsx
✗ useDebounce.ts
✗ navUser.tsx
✗ orders_new_page.tsx
```

The exported symbol is still PascalCase for components and camelCase for functions — only the **filename** is kebab-case:

```ts
// file: src/shared/components/nav-user.tsx
export function NavUser() { ... }

// file: src/shared/hooks/use-debounce.ts
export function useDebounce(...) { ... }
```

### Exceptions

- TanStack Router file-routes follow router conventions: `__root.tsx`, `_app.tsx`, `_app/orders-new.tsx`, `routeTree.gen.ts`, `{-$locale}/route.tsx` (the locale layout route) — keep these as-is.
- shadcn-generated `src/shared/components/ui/*` files are already kebab-case (`dropdown-menu.tsx`, etc.) — never rename them.
- Backend API client files in `src/shared/api/clients/` are camelCase, matching the client's exported name (`orderApi.ts`, `adminApi.ts`, `authApi.ts`) — this is a deliberate, narrow exception scoped to that one folder. The shared factory (`axios-client.ts`) stays kebab-case.

### Feature file naming (`src/features/<feature>/`)

[structure.md](./structure.md) owns this. The short
version, because it changed:

| What                                          | File                                                           |
| --------------------------------------------- | -------------------------------------------------------------- |
| The container of a feature, page, tab or step | `index.tsx`                                                    |
| Page orchestration                            | `hooks/use-<page>-page.ts` (list page: `use-list-page.ts`)     |
| Tab / step orchestration                      | `hooks/use-<tab>-tab.ts`, `hooks/use-<step>-step.ts`           |
| Server state                                  | `hooks/query/use-<thing>.ts`                                   |
| Requests                                      | `api/<domain>.api.ts`                                          |
| Types                                         | `types/types.ts`, or `types/<topic>-types.ts` once it splits   |
| Schemas                                       | `validations/validations.ts`, or `validations/<topic>.ts`      |
| Pure helpers                                  | `utils/<topic>.ts` — never `utils.ts`, `helpers.ts`, `misc.ts` |
| Static data / endpoint stand-ins              | `data/<x>-data.ts`                                             |
| Ordered tab/step lists                        | `config/tabs-config.ts`, `config/steps-config.ts`              |

The old `<feature>.<concern>.ts` pattern (`orders.line-items.api.ts`,
`profile.address.api.ts`) is **retired** — the folder already says which
feature it is, so repeating it in the filename was noise. Files still carrying
it have not been migrated yet; rename them when you touch them.

Never name a file after its folder (`detail/detail.tsx`) — the container is
`index.tsx`.

### Why

- Predictable: no debate about `OrdersNewPage.tsx` vs `OrdersNewpage.tsx` vs `ordersNewPage.tsx`.
- Case-insensitive filesystems (Windows, macOS default) won't trip on case-only differences.
- Matches the existing `src/shared/components/ui/*` shadcn convention so the codebase stays uniform.

## Variables & Functions — camelCase

Every variable, function, and parameter in TS/TSX source is **camelCase**.
This isn't lint-enforced — `oxlint` (this project's linter, not ESLint) has
no `naming-convention` rule to turn on, so this is a written convention, not
a tooling gate. Follow it by eye / on review.

```ts
✓ const draftOrderId = draft.id;
✓ function resolveOrgLabel(authOrg: string | null) { ... }

✗ const draft_order_id = draft.id;
✗ function resolve_org_label(auth_org) { ... }
```

### Exception — fields that mirror a backend API shape

Type properties that mirror a raw backend response field stay in whatever
case the backend actually sends, which in this example is snake_case
(`related_item_id`, `organization_path`, `item_type_id`,
`order_attachment_id`, etc. — see the owning backend DTO for the
canonical field list). Renaming these to camelCase would desync the type from
the wire payload it's describing. This exception is scoped to **API request/
response type properties only** — a local variable holding one of these
values, a function that computes one, or a destructured/renamed binding is
still camelCase:

```ts
// type mirrors the backend field — snake_case, as sent over the wire
interface PartyPayload {
  related_party_id: null;
  iam_organization_path: string;
}

// local variable derived from it — camelCase, per the rule above
const relatedPartyId = payload.related_party_id;
```

## Value Sets — Const Objects, Never Bare Literals

A closed set of values (a backend enum, a wizard step id, a UI state) is
declared once as an `as const` object with a type of the same name, and every
comparison, `case`, map key and type uses that object. The full rule, with
placement, exemptions and examples, lives in
[named-domain-values.md](./named-domain-values.md).

## Test IDs — Scoped kebab-case

`data-testid` values are `<scope>-<element>[-<qualifier>]` in kebab-case, and a
role or label query comes first. The full rule lives in
[test-ids.md](./test-ids.md).

## Never Use Single-Letter Variables

Always use full, descriptive names — even in short callbacks, map/filter/reduce, and loops. Single-letter names make code harder to read and search.

### What NOT to do

```ts
orders.map((o) => o.id);
users.filter((u) => u.active);
items.reduce((s, i) => s + i.price, 0);
for (const o of orders) { ... }
onChange={(v) => setValue(v)}
onChange={(e) => setName(e.target.value)}
.map((_, i) => i + 1)
```

### Do this instead

```ts
orders.map((order) => order.id);
users.filter((user) => user.active);
items.reduce((sum, item) => sum + item.price, 0);
for (const order of orders) { ... }
onChange={(next) => setValue(next)}
onChange={(event) => setName(event.target.value)}
.map((_, index) => index + 1)
```

## Common Renames

| Bad | Good                     |
| --- | ------------------------ |
| `o` | `order`, `option`, `obj` |
| `u` | `user`                   |
| `e` | `event`, `error`         |
| `v` | `value`, `next`          |
| `i` | `index`, `item`          |
| `s` | `state`, `sum`, `search` |
| `q` | `query`, `search`        |
| `t` | `tab`, `time`            |
| `n` | `count`, `pageNumber`    |
| `r` | `row`, `result`          |
| `m` | `meta`, `match`          |

The only acceptable single-letter name is the throwaway `_` (e.g. `.map((_, index) => ...)` when the first arg is unused).

## Why

- Names are read far more often than they're written.
- `order.status` immediately tells the reader what kind of object it is — `o.status` doesn't.
- Searchable: grep for `order` finds something meaningful; grep for `o` is useless.
- The few keystrokes saved are not worth the cognitive cost.
