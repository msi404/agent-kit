# Frontend Structure and Naming Standard

A general standard for organising a frontend codebase by **feature**, with
**pages nested inside features**, each page **owning its own files**. It is
written for a React + TypeScript single-page app that uses a file-based router
and a server-state library (the examples use TanStack Router, TanStack Query,
react-hook-form and zod), but the rules carry over to any component framework,
router or data layer. Section 18 lists what to adapt.

Drop this file into any project as `docs/STRUCTURE.md` (or link it from `AGENTS.md`). New code follows it
from day one; existing code is migrated with section 16.

---

## Contents

1. [Goals](#1-goals)
2. [Core principles](#2-core-principles)
3. [Top-level layout](#3-top-level-layout)
4. [The feature folder](#4-the-feature-folder)
5. [Pages](#5-pages)
6. [Where does a file go?](#6-where-does-a-file-go)
7. [Making code global](#7-making-code-global)
8. [Folder reference](#8-folder-reference)
9. [Hooks](#9-hooks)
10. [Routes](#10-routes)
11. [File templates](#11-file-templates)
12. [Naming](#12-naming)
13. [Imports and exports](#13-imports-and-exports)
14. [Tests](#14-tests)
15. [Anti-patterns](#15-anti-patterns)
16. [Migrating an existing project](#16-migrating-an-existing-project)
17. [Checklists](#17-checklists)
18. [Adapting to other stacks](#18-adapting-to-other-stacks)
19. [FAQ](#19-faq)
20. [Full example tree](#20-full-example-tree)

---

## 1. Goals

The structure exists to make four questions answerable without searching:

| Question                           | Answer comes from                                                          |
| ---------------------------------- | -------------------------------------------------------------------------- |
| Where is the code for this screen? | The URL. `/orders/42/edit` lives in `features/…/orders/pages/edit/`.       |
| Where do I put this new file?      | Who imports it (section 6). One answer, no judgment calls.                 |
| What breaks if I change this file? | Its folder. A file inside `pages/detail/` can only affect the detail page. |
| Can I delete this page?            | Yes — delete its folder and its route. Nothing else imports from it.       |

Secondary goals: small list pages, predictable file names, tests that sit next
to what they test, and a layout a new developer (or a code-generation agent)
can follow after reading one document.

---

## 2. Core principles

### 2.1 Feature first

Code is grouped by **what it is for** (orders, invoices, users), not by **what
kind of file it is** (all components together, all hooks together). A feature
folder contains every kind of file that feature needs.

### 2.2 The feature root is the main page

Every feature has one main page, almost always the **list** (`/orders`). The
feature root _is_ that page: its container is `index.tsx` and its support
folders hold what the list uses.

### 2.3 Every other page owns a folder

Create, detail, edit, and any other screen of the feature is a folder under
`pages/`. That folder has its own `index.tsx` container and its **own**
`hooks/`, `services/`, `types/`, `validations/`, `components/`, `utils/`,
`data/` for everything only that page uses.

### 2.4 Pages nest

A page that is itself a list with sub-pages repeats the same shape one level
down: `orders/pages/returns/` (a list) with `returns/create/` and
`returns/detail/` beneath it. The folder tree mirrors the URL tree.

### 2.5 Ownership decides location

A file lives in the **closest folder that contains every file that imports
it**. One page imports it → that page. Two sibling pages → their shared
parent `pages/`. The main page → the feature root. Two features → the global
`src/` folders. This one rule replaces most "where should this go?" debates.

### 2.6 Promote on the second use, never before

Everything starts as local as possible. It moves up only when a second
consumer appears. Premature sharing is the main source of accidental
coupling.

### 2.7 Containers render, hooks think

A container (`index.tsx`) is JSX only. It calls **exactly one** orchestrating
hook (`use-<page>-page.ts`) that owns state, data, derived values and
callbacks. Presentational components receive props and emit callbacks; they
never fetch.

### 2.8 Hooks are grouped by role

Inside any `hooks/` folder: server-state hooks in `query/`, filter state in
`filter/`, dialog form state in `form/`. The page hook and pure action helpers
stay at the `hooks/` root.

---

## 3. Top-level layout

```text
<project>/
├── docs/                   project documentation (this file)
├── e2e/                    end-to-end specs + fixtures
├── public/                 static files served as-is
├── scripts/                build / CI helper scripts
└── src/
    ├── routes/             file-based routes — thin: guard + loader + container
    ├── layout/             one shell per route group (dashboard, auth, public)
    ├── features/           feature folders, grouped by route group
    │   ├── auth/           login, forgot-password, …
    │   ├── dashboard/      everything behind authentication
    │   └── public/         public pages (optional)
    ├── components/         shared UI used by 2+ features
    │   ├── ui/             primitives (button, input, dialog, …)
    │   ├── table/          data table + toolbar + pagination
    │   ├── fields/         form field wrappers + read-only field
    │   ├── wrapper/        loading / error / empty / success wrapper
    │   └── shared/         composed pieces used by 2+ features
    ├── api/                HTTP clients, interceptors, error extraction
    ├── constants/          endpoints, query keys, permissions, enums
    ├── guards/             route guards (auth, guest, permission)
    ├── hooks/              global hooks used by 2+ features
    ├── services/           global services (token refresh, …)
    ├── store/              global client-state stores (auth, ui)
    ├── context/            providers (theme, query client, …)
    ├── lib/                wrappers around third-party libraries (i18n, icons, …)
    ├── types/              global types
    ├── utils/              pure helpers (formatting, dates, …)
    ├── locales/            global translation bundles
    ├── style/              design tokens + global styles
    ├── test/               test setup, render helpers, network mocks, fixtures
    └── main.tsx            app entry
```

Feature groups mirror route layout groups: `features/dashboard/` pairs with
`routes/_dashboard/`, `features/auth/` with `routes/_auth/`. They always come
in pairs.

---

## 4. The feature folder

```text
src/features/<group>/<feature>/
├── index.tsx                       <Feature>ListContainer — the main page
├── index.test.tsx                  integration test of the main page
│
├── components/                     used by the main page
│   ├── <feature>-columns.tsx       table column factory
│   ├── <feature>-stat-card.tsx     cards, toolbars, badges …
│   └── dialog/
│       └── <feature>-form-dialog.tsx   dialogs the list opens
│
├── hooks/
│   ├── use-list-page.ts            the ONE hook index.tsx calls
│   ├── <feature>-actions.ts        pure row-action / permission helpers
│   ├── query/                      server-state hooks (list, detail, mutations, lookups)
│   ├── filter/                     filter state + filter field definitions
│   └── form/                       dialog form state
│
├── services/<feature>.service.ts   HTTP calls
├── types/types.ts                  the domain model: Row, Detail, ListParams, ListResponse, Payloads
├── validations/validations.ts      schemas the main page uses (dialog forms)
├── utils/tones.ts                  status → colour/icon maps, other pure helpers
├── data/                           static data, or mocks while an endpoint is pending
├── store/<name>-store.ts           ephemeral cross-route hand-off state (optional)
├── locales/{en,ar}.json            translations for the whole feature, every page included
│
└── pages/                          every other page of the feature (section 5)
```

### What belongs at the root

Only what the **main page** uses, plus the things every page shares because
they describe the domain:

- `types/types.ts` — the domain model (every page reads it).
- `services/<feature>.service.ts` — when the list and the pages share calls.
- `hooks/query/use-list.ts` — the list query, and detail / mutation hooks when
  the list also uses them (for example, delete from a row action).
- `utils/tones.ts` — when list cells and detail headers share status colours.
- `locales/` — one bundle for the whole feature.

If the main page does not import a file and it is not domain-wide, it does not
belong at the root.

### Single-page features

A feature with one screen (settings, profile, dashboard home) has no
`pages/` folder. The root `index.tsx` is the only container.

```text
src/features/dashboard/settings/
├── index.tsx
├── components/
├── hooks/use-settings-page.ts
├── hooks/query/
├── services/
├── types/types.ts
└── locales/
```

---

## 5. Pages

### 5.1 Anatomy of a page

```text
pages/<page>/
├── index.tsx                       <Feature><Page>Container — rendered by the route
├── index.test.tsx                  integration test
├── hooks/
│   ├── use-<page>-page.ts          the ONE hook index.tsx calls
│   ├── <x>-actions.ts              page-only pure helpers
│   ├── query/                      page-only server-state hooks
│   ├── filter/                     page-only filter state
│   └── form/                       page-only dialog form state
├── services/                       page-only HTTP calls
├── types/                          page-only types (payloads, view models)
├── validations/                    page-only schemas and defaults
├── components/                     page-only components
├── utils/                          page-only helpers and tone maps
└── data/                           page-only static data
```

Create only the folders a page needs. The smallest valid page is two files:

```text
pages/detail/
├── index.tsx
└── hooks/use-detail-page.ts
```

### 5.2 Standard pages

| Page folder     | URL                                           | Container              | Page hook            |
| --------------- | --------------------------------------------- | ---------------------- | -------------------- |
| feature root    | `/orders`                                     | `OrdersListContainer`  | `use-list-page.ts`   |
| `pages/create/` | `/orders/new`                                 | `OrderCreateContainer` | `use-create-page.ts` |
| `pages/detail/` | `/orders/:orderId`                            | `OrderDetailContainer` | `use-detail-page.ts` |
| `pages/edit/`   | `/orders/:orderId/edit`                       | `OrderEditContainer`   | `use-edit-page.ts`   |
| `pages/<role>/` | `/orders/:orderId/<role>` or `/orders/<role>` | `Order<Role>Container` | `use-<role>-page.ts` |

A page folder is named after its role (`create`, `detail`, `edit`) or its URL
segment (`returns`, `timeline`, `print`, `import`).

### 5.3 Sharing between pages

When two sibling pages need the same file and the main page does not, the file
moves to a folder of the same kind directly under `pages/`:

```text
pages/
├── components/<x>.tsx       shared by 2+ pages
├── hooks/query/<x>.ts
├── services/<x>.service.ts
├── types/types.ts
├── validations/validations.ts   e.g. the base form schema shared by create + edit
├── create/
├── detail/
└── edit/
```

The same rule applies at every level: shared by sibling pages under
`pages/returns/` → `pages/returns/components/`, and so on.

### 5.4 Nested pages

When a page is a list with its own sub-pages, it takes the shape of a feature
root:

```text
orders/
├── index.tsx                             /orders
└── pages/
    ├── detail/                           /orders/:orderId
    │   ├── index.tsx
    │   └── hooks/use-detail-page.ts
    └── returns/                          /orders/returns — nested list
        ├── index.tsx                     ReturnsListContainer
        ├── components/return-columns.tsx
        ├── hooks/
        │   ├── use-returns-page.ts
        │   ├── return-actions.ts
        │   └── query/use-returns-list.ts
        ├── services/returns.service.ts
        ├── types/types.ts
        ├── create/                       /orders/returns/new
        │   ├── index.tsx
        │   ├── hooks/use-create-page.ts
        │   ├── components/return-form.tsx
        │   └── validations/validations.ts
        └── detail/                       /orders/returns/:returnId
            ├── index.tsx
            └── hooks/use-detail-page.ts
```

A nested list's own sub-pages sit **directly** inside it (`returns/create/`),
not in another `pages/` level. Add a second `pages/` level only if a nested
list grows its own shared folders and the flat layout becomes crowded.

**When to nest, when to split.** Nest when the sub-screens belong to the
parent's domain and URL (`/orders/returns`). Make a separate feature when the
thing has its own top-level URL and navigation entry (`/returns`).

### 5.5 Dialogs versus pages

A screen with its own URL is a page. A form or detail view that opens over
the current page without changing the URL is a **dialog component** that
lives in the `components/` of the page that opens it, with its form state in
that page's `hooks/form/`.

---

## 6. Where does a file go?

Decide by **who imports it**. Walk down this table and stop at the first row
that matches.

| Imported by                                                | Location                                                                                    |
| ---------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| 2+ features                                                | global `src/` folder (`src/components/`, `src/hooks/`, `src/utils/` …)                      |
| the main page of this feature (or it describes the domain) | feature root                                                                                |
| 2+ sibling pages, not the main page                        | shared folder in their common parent `pages/`                                               |
| exactly one page                                           | that page's folder                                                                          |
| only one component inside a page                           | still the page's `components/` — or inline in that component's file if it is a small helper |

Mechanically: **the file lives in the deepest folder that contains every file
importing it**, placed in the sub-folder that matches its kind (`hooks/`,
`services/` …).

### Direction of imports

```text
src/ globals  ←  feature root  ←  pages/ shared  ←  pages/<page>  ←  pages/<page>/<sub-page>
```

Arrows point from importer to imported. Imports only go **up or sideways
within the same folder**:

- A page may import from its own folder, its parent `pages/` shared folders,
  the feature root, and `src/` globals.
- A page never imports from a **sibling** page. Move the shared code up.
- The feature root never imports from `pages/`.
- A feature never imports another feature's internals. Promote to `src/`.

### Worked decisions

| Situation                                                             | Decision                                                                                          |
| --------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| A status badge map used by list cells and the detail header           | `utils/tones.ts` at the feature root                                                              |
| The create form schema, also reused by edit                           | `pages/validations/validations.ts`, extended in `pages/create/validations/` if create adds fields |
| A query for the detail page's "history" tab                           | `pages/detail/hooks/query/use-order-history.ts`                                                   |
| The delete mutation, called from list row actions and the detail page | root `hooks/query/use-order-mutations.ts`                                                         |
| An address block shown on detail and print pages                      | `pages/components/address-block.tsx`                                                              |
| A date-range picker now needed by orders and invoices                 | `src/components/shared/date-range-filter.tsx`                                                     |

---

## 7. Making code global

"Global" means a file under `src/` outside `features/`, available to every
feature. Code becomes global in exactly one situation: **a second feature
needs it**. Until then it stays in its feature, however reusable it looks.

### 7.1 When to promote

| Situation                                                                   | Promote?                                                                |
| --------------------------------------------------------------------------- | ----------------------------------------------------------------------- |
| A second feature imports it, or is about to (you are writing that code now) | Yes                                                                     |
| It "could be useful elsewhere" but nothing else uses it yet                 | No — wait                                                               |
| Two features have near-copies of the same component or hook                 | Yes — merge into one global version                                     |
| Another feature needs a small part of a larger file                         | Promote only that part; leave the rest in the feature                   |
| Another page **of the same feature** needs it                               | No — that is `pages/`-level or the feature root (section 6), not global |
| It is app infrastructure (HTTP client, auth, theme, i18n setup)             | Global from the start — it belongs to no feature                        |

### 7.2 Where each kind of file goes

| Kind of file                                                 | Global location                       | Example                                                           |
| ------------------------------------------------------------ | ------------------------------------- | ----------------------------------------------------------------- |
| UI primitive (button, input, dialog, select)                 | `src/components/ui/`                  | `src/components/ui/dialog.tsx`                                    |
| Form field wrapper                                           | `src/components/fields/`              | `src/components/fields/date-field.tsx`                            |
| Table building block                                         | `src/components/table/`               | `src/components/table/data-table-toolbar.tsx`                     |
| Composed component used by 2+ features                       | `src/components/shared/`              | `src/components/shared/date-range-filter.tsx`                     |
| Dialog used by 2+ features                                   | `src/components/dialog/`              | `src/components/dialog/confirm-dialog.tsx`                        |
| Hook without server data (UI state, pagination, debounce)    | `src/hooks/`                          | `src/hooks/use-pagination.ts`, `src/hooks/use-debounced-value.ts` |
| Server-state hook shared by features (lookups, current user) | `src/hooks/query/`                    | `src/hooks/query/use-departments-lookup.ts`                       |
| Service shared by features                                   | `src/services/`                       | `src/services/lookups.service.ts`                                 |
| Type used by 2+ features                                     | `src/types/<topic>.ts`                | `src/types/lookup.ts`, `src/types/table.ts`                       |
| Schema piece (email, phone, password rules)                  | `src/validations/` (or `src/schema/`) | `src/validations/phone.ts`                                        |
| Pure helper                                                  | `src/utils/<topic>.ts`                | `src/utils/format.ts`, `src/utils/money.ts`                       |
| Status → tone map used by 2+ features                        | `src/utils/<topic>-status.ts`         | `src/utils/approval-status.ts`                                    |
| Client state shared by features                              | `src/store/<name>-store.ts`           | `src/store/ui-store.ts`                                           |
| Constant, enum, endpoint, query key, permission              | `src/constants/`                      | `src/constants/enums.ts`                                          |
| Translation used by 2+ features or by a layout               | global bundle `src/locales/`          | `common.save`, `status.active`                                    |
| Wrapper around a third-party library                         | `src/lib/`                            | `src/lib/icons.tsx`, `src/lib/i18n/`                              |
| Provider                                                     | `src/context/`                        | `src/context/theme-provider.tsx`                                  |

Keep the same file-naming rules (section 12) and the same role folders
(`hooks/query/` …) at the global level.

### 7.3 How to promote, step by step

1. **Confirm the second consumer.** Name the feature that needs it. If you
   cannot, stop.
2. **Pick the destination** from the table in 7.2.
3. **Remove feature knowledge.** A global file must not import from any
   feature. Replace feature types with generic ones or a generic parameter,
   hardcoded feature strings with props or global translation keys, and
   feature query keys with global ones.

   ```tsx
   // before — features/orders/components/status-filter.tsx
   interface Props {
     value: OrderStatus;
     onChange: (value: OrderStatus) => void;
   }

   // after — src/components/shared/status-filter.tsx
   interface StatusFilterProps<T extends string> {
     value: T;
     options: { value: T; label: string }[];
     onChange: (value: T) => void;
   }
   ```

4. **Rename if the name is feature-specific.** `OrderDateRange` becomes
   `DateRangeFilter`; `use-order-lookups.ts` becomes `use-customers-lookup.ts`
   if that is what it really fetches.
5. **Move the file and its test together**, keeping the test beside it.
6. **Update every import.** Global code is always imported with the alias
   (`@/components/shared/date-range-filter`), never with a relative path
   climbing out of a feature.
7. **Move its translations.** Keys the component renders go from the feature
   bundle to the global bundle, in every language. Leave feature-specific
   labels in the feature and pass them as props.
8. **Move its constants.** Query keys, endpoints and enums it depends on move
   to `src/constants/` if they are no longer feature-owned.
9. **Delete the old copy.** No re-export left behind in the feature; fix the
   imports instead.
10. **Verify:** typecheck, tests of both features, and the new global test.

### 7.4 Rules for global code

- **Global never imports features.** Imports point from `features/` to `src/`,
  never back. A global file that needs feature data receives it through props
  or parameters.
- **Generic over specific.** Name and type global code by what it does, not by
  who first used it.
- **No feature translations.** Global code uses global keys or takes labels as
  props.
- **Tested on its own**, beside the file, without a feature around it.
- **Stable API.** Changing a global component's props affects every feature;
  prefer adding optional props to changing existing ones.

### 7.5 Demoting

If a global file ends up with a single consumer again (the other feature was
removed or rewritten), move it back into that feature. Global folders should
only contain code that is genuinely shared today.

### 7.6 Worked example

The orders list has a date-range filter. The invoices list now needs one too.

```text
before
src/features/dashboard/orders/components/order-date-range.tsx
src/features/dashboard/orders/components/order-date-range.test.tsx
src/features/dashboard/orders/locales/en.json   → "orders.filter.from", "orders.filter.to"

after
src/components/shared/date-range-filter.tsx          DateRangeFilter, generic props
src/components/shared/date-range-filter.test.tsx
src/locales/en.json                                  → "common.dateRange.from", "common.dateRange.to"
src/features/dashboard/orders/hooks/filter/use-orders-filters.ts     imports @/components/shared/…
src/features/dashboard/invoices/hooks/filter/use-invoices-filters.ts imports @/components/shared/…
```

---

## 8. Folder reference

| Folder          | Contains                                                                         | Does not contain                                 |
| --------------- | -------------------------------------------------------------------------------- | ------------------------------------------------ |
| `index.tsx`     | the container: layout, JSX, one page-hook call                                   | state logic, fetching, formatting                |
| `components/`   | presentational components, dialogs, column factories                             | fetching, mutations, navigation logic            |
| `hooks/`        | the page hook, `*-actions.ts` helpers                                            | hooks of other roles (they go in sub-folders)    |
| `hooks/query/`  | every `useQuery` / `useMutation` / lookup hook                                   | UI state, toasts                                 |
| `hooks/filter/` | filter values, setters, reset, pagination, list params, filter field definitions | fetching                                         |
| `hooks/form/`   | dialog form state: schema resolver, defaults, reset-on-open, submit              | page navigation                                  |
| `services/`     | free async functions that call the HTTP client and return the payload            | caching, toasts, UI state                        |
| `types/`        | interfaces and type aliases                                                      | runtime code                                     |
| `validations/`  | schemas, inferred form types, default form values, step counts                   | submit logic                                     |
| `utils/`        | pure functions and constant maps (tones, formatters)                             | hooks, JSX components                            |
| `data/`         | static data and pending-endpoint mocks                                           | anything that should come from the API long-term |
| `store/`        | ephemeral client-state hand-off between routes                                   | server data (that belongs to the query cache)    |
| `locales/`      | translation bundles for the feature                                              | strings used by global layouts                   |

---

## 9. Hooks

### 9.1 Layout

```text
hooks/
├── use-<page>-page.ts         orchestration — one per container
├── <x>-actions.ts             pure helpers (not hooks): canX(row), getXRowActions(...)
├── query/
│   ├── use-list.ts            useXList(params)
│   ├── use-<x>-details.ts     useX(id) / useXDetails(id)
│   ├── use-<x>-mutations.ts   useCreateX / useUpdateX / useDeleteX
│   └── use-<x>-lookups.ts     dropdown / reference-data queries
├── filter/
│   ├── use-<x>-filters.ts     values, setFilter, reset, pagination, listParams
│   └── use-<x>-filter-fields.ts   filter field definitions for the toolbar
└── form/
    └── use-<x>-form-dialog.ts     form state for a create/edit dialog
```

Small features may keep list, detail and mutations together in
`query/use-list.ts`. Split into `use-<x>-details.ts` and
`use-<x>-mutations.ts` when the file passes roughly 150 lines.

### 9.2 The page hook

The page hook is the only hook a container calls. It owns:

- pagination, filters, sorting and debounced search (typically 300–400 ms),
  resetting pagination whenever a filter changes;
- the query hooks the page reads, and the mutations it triggers;
- dialog open/close state and the current dialog target;
- navigation callbacks;
- derived data the JSX needs (`items`, `totalCount`, `isEmpty`, formatted
  labels).

It returns one object; the container destructures what it renders.

### 9.3 Query hooks

- Keys come from one query-key factory (`qk.<feature>.all / list(params) /
detail(id)`), never inline arrays.
- Mutations invalidate the feature's `all` key (and `detail(id)` when
  relevant) on success.
- No toasts, no navigation. Notifications belong to the HTTP client or the
  page hook.
- `enabled` guards every query that depends on an id or a selection.

### 9.4 Filter hooks

Create `hooks/filter/` when a list has more than one filter. The filters hook
returns `values`, `setFilter(patch)`, `reset()`, the pagination object and the
ready-to-send `listParams`. The filter-fields hook turns values and lookups
into the field definitions the toolbar renders.

### 9.5 Form hooks

Dialog forms keep their state in `hooks/form/use-<x>-form-dialog.ts`: resolver,
defaults, reset when the dialog opens with a new target, and the submit
handler. Full-page forms (a create page) keep this logic in the page hook
instead — the page _is_ the form.

### 9.6 Action helpers

`<x>-actions.ts` holds pure functions — `canEditX(row)`, `canDeleteX(row)`,
`getXRowActions({ t, onEdit, onDelete, … })`. They take everything as
arguments, call no hooks, and are trivial to unit-test.

---

## 10. Routes

Route files are thin. They guard, load, and render a container imported **by
folder**.

| Route file                                       | URL                         | Imports                                    |
| ------------------------------------------------ | --------------------------- | ------------------------------------------ |
| `routes/_dashboard/orders/index.tsx`             | `/orders`                   | `@/features/dashboard/orders`              |
| `routes/_dashboard/orders/new.tsx`               | `/orders/new`               | `@/features/dashboard/orders/pages/create` |
| `routes/_dashboard/orders/$orderId/index.tsx`    | `/orders/:orderId`          | `…/orders/pages/detail`                    |
| `routes/_dashboard/orders/$orderId/edit.tsx`     | `/orders/:orderId/edit`     | `…/orders/pages/edit`                      |
| `routes/_dashboard/orders/returns/index.tsx`     | `/orders/returns`           | `…/orders/pages/returns`                   |
| `routes/_dashboard/orders/returns/new.tsx`       | `/orders/returns/new`       | `…/orders/pages/returns/create`            |
| `routes/_dashboard/orders/returns/$returnId.tsx` | `/orders/returns/:returnId` | `…/orders/pages/returns/detail`            |

A route file does three things:

1. `beforeLoad` — auth / permission guard.
2. `loader` — load the feature's translation bundle (and optionally prefetch).
3. `component` — render the container. When the container needs URL params or
   search params, a small local `RouteComponent` reads them and passes them as
   props, so containers never depend on the router's param API.

---

## 11. File templates

Templates use an example feature `orders`. Replace names, keep the shapes.

### 11.1 Types — `types/types.ts`

```ts
export interface OrderRow {
  id: string;
  order_number: string;
  customer_name: string;
  status: OrderStatus;
  total: number;
  created_at: string;
}

export interface OrderDetail extends OrderRow {
  items: OrderItem[];
  notes: string | null;
}

export interface OrderItem {
  product_id: string;
  product_name: string;
  quantity: number;
  unit_price: number;
}

export interface OrderListParams {
  skip: number;
  take: number;
  search?: string;
  status?: OrderStatus;
}

export interface OrderListResponse {
  items: OrderRow[];
  total_count: number;
}

export interface CreateOrderPayload {
  customer_id: string;
  items: { product_id: string; quantity: number }[];
}

export type OrderStatus = 'draft' | 'confirmed' | 'shipped' | 'cancelled';
```

Backend field names stay exactly as the API sends them. Request parameters use
the client's convention (camelCase here).

### 11.2 Service — `services/orders.service.ts`

```ts
import { api } from '@/api/client';
import { endpoints } from '@/constants/api';
import type {
  CreateOrderPayload,
  OrderDetail,
  OrderListParams,
  OrderListResponse,
} from '../types/types';

export async function fetchOrders(
  params: OrderListParams,
): Promise<OrderListResponse> {
  const { data } = await api.get<OrderListResponse>(endpoints.orders.list, {
    params,
  });
  return data;
}

export async function fetchOrder(id: string): Promise<OrderDetail> {
  const { data } = await api.get<OrderDetail>(endpoints.orders.detail(id));
  return data;
}

export async function createOrder(
  payload: CreateOrderPayload,
): Promise<OrderDetail> {
  const { data } = await api.post<OrderDetail>(
    endpoints.orders.create,
    payload,
  );
  return data;
}
```

### 11.3 Query hooks — `hooks/query/use-list.ts`

```ts
import { useMutation, useQuery, useQueryClient } from '@tanstack/react-query';
import { qk } from '@/constants/query-keys';
import {
  createOrder,
  fetchOrder,
  fetchOrders,
} from '../../services/orders.service';
import type { CreateOrderPayload, OrderListParams } from '../../types/types';

export function useOrdersList(params: OrderListParams) {
  return useQuery({
    queryKey: qk.orders.list(params),
    queryFn: () => fetchOrders(params),
  });
}

export function useOrder(id: string) {
  return useQuery({
    queryKey: qk.orders.detail(id),
    queryFn: () => fetchOrder(id),
    enabled: id !== '',
  });
}

export function useCreateOrder() {
  const queryClient = useQueryClient();
  return useMutation({
    mutationFn: (payload: CreateOrderPayload) => createOrder(payload),
    onSuccess: () => {
      void queryClient.invalidateQueries({ queryKey: qk.orders.all });
    },
  });
}
```

### 11.4 Action helpers — `hooks/order-actions.ts`

```ts
import type { OrderRow } from '../types/types';

export function canEditOrder(row: OrderRow): boolean {
  return row.status === 'draft';
}

export function canCancelOrder(row: OrderRow): boolean {
  return row.status === 'draft' || row.status === 'confirmed';
}
```

### 11.5 List page hook — `hooks/use-list-page.ts`

```ts
import { useNavigate } from '@tanstack/react-router';
import { useCallback, useEffect, useMemo, useState } from 'react';
import { usePagination } from '@/hooks/use-pagination';
import { useOrdersList } from './query/use-list';

const PAGE_SIZE = 10;
const SEARCH_DEBOUNCE_MS = 400;

export function useOrdersListPage() {
  const navigate = useNavigate();
  const { skip, take, reset, toTablePagination } = usePagination({
    pageSize: PAGE_SIZE,
  });
  const [search, setSearch] = useState('');
  const [debouncedSearch, setDebouncedSearch] = useState('');

  useEffect(() => {
    const id = setTimeout(() => {
      setDebouncedSearch(search.trim());
      reset();
    }, SEARCH_DEBOUNCE_MS);
    return () => {
      clearTimeout(id);
    };
  }, [search, reset]);

  const query = useOrdersList({
    skip,
    take,
    search: debouncedSearch || undefined,
  });

  const items = useMemo(() => query.data?.items ?? [], [query.data]);

  const openOrder = useCallback(
    (id: string) => {
      void navigate({ to: '/orders/$orderId', params: { orderId: id } });
    },
    [navigate],
  );

  return {
    query,
    items,
    search,
    setSearch,
    openOrder,
    serverPagination: toTablePagination(query.data?.total_count ?? 0),
  };
}
```

### 11.6 Column factory — `components/order-columns.tsx`

```tsx
import type { TFunction } from 'i18next';
import type { Column } from '@/types/table';
import type { OrderRow } from '../types/types';

interface Params {
  t: TFunction;
}

export function getOrderColumns({ t }: Params): Column<OrderRow>[] {
  return [
    {
      id: 'number',
      header: t('orders.col.number'),
      accessor: (r) => r.order_number,
    },
    {
      id: 'customer',
      header: t('orders.col.customer'),
      accessor: (r) => r.customer_name,
    },
    { id: 'total', header: t('orders.col.total'), accessor: (r) => r.total },
  ];
}
```

Column factories are pure: they take `t` and any handlers, and return data.
The container memoises them.

### 11.7 List container — `index.tsx`

```tsx
import { useMemo } from 'react';
import { useTranslation } from 'react-i18next';
import { DataTable } from '@/components/table/data-table';
import { getOrderColumns } from './components/order-columns';
import { useOrdersListPage } from './hooks/use-list-page';

export default function OrdersListContainer() {
  const { t } = useTranslation();
  const page = useOrdersListPage();
  const columns = useMemo(() => getOrderColumns({ t }), [t]);

  return (
    <div className="space-y-4">
      <h1>{t('orders.title')}</h1>
      <DataTable
        data={page.items}
        columns={columns}
        isLoading={page.query.isLoading}
        isError={page.query.isError}
        onRetry={() => {
          void page.query.refetch();
        }}
        onRowClick={(row) => {
          page.openOrder(row.id);
        }}
        serverPagination={page.serverPagination}
      />
    </div>
  );
}
```

### 11.8 Page hook and container — `pages/detail/`

```ts
// pages/detail/hooks/use-detail-page.ts
import { useOrder } from '../../../hooks/query/use-list';
import { useOrderHistory } from './query/use-order-history';

interface Params {
  orderId: string;
  onBack: () => void;
}

export function useOrderDetailPage({ orderId, onBack }: Params) {
  const query = useOrder(orderId);
  const history = useOrderHistory(orderId);
  return { query, history, onBack };
}
```

```tsx
// pages/detail/index.tsx
import { useTranslation } from 'react-i18next';
import { Wrapper } from '@/components/wrapper/loading-wrapper';
import { OrderSummary } from './components/order-summary';
import { useOrderDetailPage } from './hooks/use-detail-page';

interface Props {
  orderId: string;
  onBack: () => void;
}

export default function OrderDetailContainer({ orderId, onBack }: Props) {
  const { t } = useTranslation();
  const page = useOrderDetailPage({ orderId, onBack });

  return (
    <Wrapper
      isLoading={page.query.isLoading}
      error={page.query.error}
      data={page.query.data}
      emptyMessage={t('orders.detail.notFound')}
      onRetry={() => {
        void page.query.refetch();
      }}
    >
      {(order) => <OrderSummary order={order} history={page.history.data} />}
    </Wrapper>
  );
}
```

### 11.9 Validation — `pages/create/validations/validations.ts`

```ts
import { z } from 'zod';

export const createOrderSchema = z.object({
  customer_id: z.string().min(1, { message: 'orders.form.customerRequired' }),
  notes: z.string().max(500).optional(),
});

export type CreateOrderValues = z.infer<typeof createOrderSchema>;

export const defaultCreateOrderForm: CreateOrderValues = {
  customer_id: '',
  notes: '',
};
```

Messages are translation keys, not text.

### 11.10 Route — `routes/_dashboard/orders/$orderId/index.tsx`

```tsx
import { createFileRoute, useNavigate } from '@tanstack/react-router';
import { PERMS } from '@/constants/permissions';
import OrderDetailContainer from '@/features/dashboard/orders/pages/detail';
import { requirePermission } from '@/guards/route-guards';
import { loadFeatureLocale } from '@/lib/i18n/i18n';

export const Route = createFileRoute('/_dashboard/orders/$orderId/')({
  beforeLoad: () => {
    requirePermission(PERMS.orders.view);
  },
  loader: () => loadFeatureLocale('dashboard/orders'),
  component: RouteComponent,
});

function RouteComponent() {
  const { orderId } = Route.useParams();
  const navigate = useNavigate();
  return (
    <OrderDetailContainer
      orderId={orderId}
      onBack={() => {
        void navigate({ to: '/orders' });
      }}
    />
  );
}
```

---

## 12. Naming

### 12.1 Files and folders

**kebab-case for every file and folder.** PascalCase appears only inside code.

| What                                | File                                                                   | Example                                                                                 |
| ----------------------------------- | ---------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| Container                           | `index.tsx` (feature root and every page folder)                       | `orders/index.tsx`, `orders/pages/detail/index.tsx`                                     |
| Component                           | `<thing>.tsx`                                                          | `order-summary.tsx`, `order-status-badge.tsx`                                           |
| Dialog                              | `<thing>-dialog.tsx`, `<thing>-form-dialog.tsx`                        | `cancel-order-dialog.tsx`, `order-form-dialog.tsx`                                      |
| Column factory                      | `<feature>-columns.tsx`                                                | `order-columns.tsx`                                                                     |
| List page hook                      | `use-list-page.ts`                                                     |                                                                                         |
| Page hook                           | `use-<page>-page.ts`                                                   | `use-detail-page.ts`, `use-create-page.ts`, `use-returns-page.ts`                       |
| Query hooks                         | `query/use-<thing>.ts`                                                 | `use-list.ts`, `use-order-details.ts`, `use-order-mutations.ts`, `use-order-lookups.ts` |
| Filter hooks                        | `filter/use-<x>-filters.ts`, `filter/use-<x>-filter-fields.ts`         | `use-orders-filters.ts`                                                                 |
| Form hook                           | `form/use-<x>-form-dialog.ts`                                          | `use-order-form-dialog.ts`                                                              |
| Action helpers                      | `<x>-actions.ts`                                                       | `order-actions.ts`                                                                      |
| Service                             | `<domain>.service.ts`                                                  | `orders.service.ts`, `order-history.service.ts`                                         |
| Types                               | `types/types.ts`; split by topic when large (`types/<topic>-types.ts`) | `types/history-types.ts`                                                                |
| Validation                          | `validations/validations.ts`; or `validations/<topic>.ts`              | `validations/return-request.ts`                                                         |
| Tone maps                           | `utils/tones.ts`                                                       |                                                                                         |
| Static data                         | `data/<x>-data.ts`                                                     | `order-statuses-data.ts`                                                                |
| Store                               | `store/<name>-store.ts`                                                | `checkout-store.ts`                                                                     |
| Config                              | `<x>-config.ts`                                                        | `nav-config.ts`                                                                         |
| Constants                           | kebab-case                                                             | `query-keys.ts`, `permissions.ts`, `api.ts`                                             |
| Translations                        | `locales/<lang>.json`                                                  | `locales/en.json`                                                                       |
| Unit / component / integration test | `<source>.test.ts(x)` beside the source                                | `order-actions.test.ts`, `index.test.tsx`                                               |
| End-to-end spec                     | `e2e/<flow>.spec.ts`                                                   | `e2e/orders.spec.ts`                                                                    |
| Route file                          | router convention                                                      | `index.tsx`, `new.tsx`, `$orderId/index.tsx`, `route.tsx`                               |

**Folder names:** `components/`, `hooks/`, `hooks/query/`, `hooks/filter/`,
`hooks/form/`, `services/`, `types/`, `validations/`, `utils/`, `data/`,
`store/`, `locales/`, `pages/`. Page folders use the role or URL segment:
`create/`, `detail/`, `edit/`, `returns/`, `timeline/`.

**Feature folders** use the plural entity name as it appears in the URL:
`orders/`, `invoices/`, `user-roles/`.

### 12.2 Names in code

| What             | Rule                                                      | Example                                                                 |
| ---------------- | --------------------------------------------------------- | ----------------------------------------------------------------------- |
| List container   | `<Feature>ListContainer`                                  | `OrdersListContainer`                                                   |
| Page container   | `<Entity><Page>Container`                                 | `OrderDetailContainer`, `OrderCreateContainer`, `ReturnDetailContainer` |
| Component        | PascalCase noun                                           | `OrderSummary`, `OrderStatusBadge`                                      |
| Layout           | `<Name>Layout`                                            | `DashboardLayout`                                                       |
| List page hook   | `use<Feature>ListPage`                                    | `useOrdersListPage`                                                     |
| Page hook        | `use<Entity><Page>Page`                                   | `useOrderDetailPage`, `useReturnCreatePage`                             |
| List query       | `use<Feature>List`                                        | `useOrdersList`                                                         |
| Detail query     | `use<Entity>` or `use<Entity>Details`                     | `useOrder`, `useOrderDetails`                                           |
| Lookup query     | `use<Entity>Lookup(s)`                                    | `useOrdersLookup`                                                       |
| Mutation         | `use<Verb><Entity>`                                       | `useCreateOrder`, `useUpdateOrder`, `useCancelOrder`                    |
| Filter hooks     | `use<Feature>Filters`, `use<Feature>FilterFields`         | `useOrdersFilters`                                                      |
| Form hook        | `use<Entity>FormDialog`                                   | `useOrderFormDialog`                                                    |
| Service function | verb first                                                | `fetchOrders`, `fetchOrder`, `createOrder`, `cancelOrder`               |
| Service object   | `<name>Service` (for grouped auth-like APIs)              | `loginService.login`                                                    |
| Column factory   | `get<Entity>Columns`                                      | `getOrderColumns`                                                       |
| Row actions      | `get<Entity>RowActions`, `can<Verb><Entity>`              | `getOrderRowActions`, `canCancelOrder`                                  |
| Store hook       | `use<Name>Store`                                          | `useCheckoutStore`                                                      |
| Types            | PascalCase noun + role suffix, no `I` prefix              | `OrderRow`, `OrderDetail`, `OrderListParams`, `CreateOrderPayload`      |
| Props            | `Props` (local), `<Component>Props` (exported)            | `OrderSummaryProps`                                                     |
| Schema           | `<x>Schema` + `<X>Values` + `default<X>Form`              | `createOrderSchema`, `CreateOrderValues`, `defaultCreateOrderForm`      |
| Constants        | SCREAMING_SNAKE_CASE                                      | `PAGE_SIZE`, `ORDER_STATUS_TONE`                                        |
| Booleans         | `is` / `has` / `can` / `should`                           | `isLoading`, `hasItems`, `canEdit`                                      |
| Handlers         | `handle<Event>` inside a component, `on<Event>` as a prop | `handleSubmit`, `onRowClick`                                            |
| Backend fields   | exactly as the API sends them                             | `customer_name`, `total_count`                                          |
| Request params   | client convention (camelCase)                             | `skip`, `take`, `customerId`                                            |
| Query keys       | `qk.<feature>.all / list(params) / detail(id)`            | `qk.orders.detail(id)`                                                  |
| Endpoints        | `endpoints.<feature>.list / detail(id) / …`               | `endpoints.orders.detail(id)`                                           |
| Permissions      | `PERMS.<feature>.<action>`                                | `PERMS.orders.edit`                                                     |
| Translation keys | one camelCase root per feature, nested camelCase          | `orders.detail.notFound`                                                |
| Test ids         | scoped kebab-case ([test-ids.md](./test-ids.md))          | `orders-list-table`                                                     |

### 12.3 Type suffixes

| Suffix         | Meaning                                                     |
| -------------- | ----------------------------------------------------------- |
| `Row`          | one item in a list response                                 |
| `Detail`       | the full record from a detail endpoint                      |
| `ListParams`   | query parameters sent to a list endpoint                    |
| `ListResponse` | the list endpoint's response shape                          |
| `Payload`      | a request body (`CreateOrderPayload`, `UpdateOrderPayload`) |
| `Values`       | form values inferred from a schema                          |
| `Context`      | an object handed between routes or steps                    |
| `Option`       | a `{ value, label }` item for selects                       |

### 12.4 Never

- camelCase or PascalCase file names (`OrderForm.tsx`, `useList.ts`).
- snake_case files, `I`-prefixed interfaces, abbreviations (`btn`, `ord`, `cfg`).
- Underscore-prefixed identifiers (`_retry`) — use `isRetry`.
- A file named after its folder (`detail/detail.tsx`).
- Generic catch-all files (`helpers.ts`, `misc.ts`, `common.ts`).

---

## 13. Imports and exports

### Exports

- A container file has exactly one export: the default-exported container.
- Every other file uses **named** exports only.
- No barrel `index.ts` files that re-export. Import each file directly. A
  folder's `index.tsx` is always a real container.
- Type-only imports use `import type`.

### Imports

- Order: third-party, then absolute (`@/…`), then relative. Let the formatter
  sort them.
- Inside a feature, import with **relative** paths
  (`../hooks/query/use-list`). This keeps a feature movable.
- Across features and into global folders, import with the **alias**
  (`@/components/…`).
- Route files import containers by folder with the alias:
  `@/features/dashboard/orders/pages/detail`.
- Follow the import direction in section 6: up or within, never sideways into
  a sibling page, never into another feature's internals.

---

## 14. Tests

Tests sit **next to the file they test** with the same name plus `.test`.

```text
orders/
├── index.tsx
├── index.test.tsx                      integration: list page
├── hooks/
│   ├── order-actions.ts
│   ├── order-actions.test.ts           unit
│   └── query/
│       ├── use-list.ts
│       └── use-list.test.ts            unit (hook)
├── components/
│   ├── order-columns.tsx
│   └── order-columns.test.tsx          component
└── pages/
    └── detail/
        ├── index.tsx
        ├── index.test.tsx              integration: detail page
        └── components/
            ├── order-summary.tsx
            └── order-summary.test.tsx  component
```

| Layer       | What                                                               | Where                                 |
| ----------- | ------------------------------------------------------------------ | ------------------------------------- |
| Unit        | action helpers, validations, utils, column factories, hooks        | beside the source                     |
| Component   | every presentational component                                     | beside the component                  |
| Integration | every container, rendered with its real hooks and a mocked network | `index.test.tsx` beside the container |
| End-to-end  | each user flow across pages                                        | `e2e/<feature>.spec.ts`               |

Mock the network, not your own modules: the HTTP client, the query cache and
the loading/error/empty states are part of what an integration test covers.
Moving a file means moving its test with it.

Tests find elements by role or label first; test ids follow
[test-ids.md](./test-ids.md).

---

## 15. Anti-patterns

| Don't                                                                          | Do                                                                         |
| ------------------------------------------------------------------------------ | -------------------------------------------------------------------------- |
| `pages/detail/detail.tsx` — file named after its folder                        | `pages/detail/index.tsx`                                                   |
| Split one entity into `order-create/`, `order-detail/`, `order-edit/` features | one `orders/` feature with `pages/create/`, `pages/detail/`, `pages/edit/` |
| Put detail-only tabs, hooks and services at the feature root                   | put them in `pages/detail/`                                                |
| Import `pages/create/…` from `pages/edit/…`                                    | move the shared file to `pages/<kind>/`                                    |
| Import another feature's hook                                                  | promote it to `src/hooks/`                                                 |
| A container that calls five hooks and holds `useState`                         | one page hook; the container renders                                       |
| Fetching inside a presentational component                                     | pass data through props from the page hook                                 |
| `useEffect` + `fetch` for server data                                          | a query hook in `hooks/query/`                                             |
| Server data copied into a global store                                         | read it from the query cache                                               |
| Barrel `index.ts` re-exporting a folder                                        | import files directly                                                      |
| Promote a component to `src/` "because it might be reused"                     | wait for the second feature that needs it                                  |
| A `utils.ts` or `helpers.ts` catch-all                                         | a named file per concern (`tones.ts`, `money.ts`)                          |
| Tests in `__tests__/`                                                          | `<file>.test.ts(x)` beside the file                                        |
| PascalCase or camelCase file names                                             | kebab-case                                                                 |

---

## 16. Migrating an existing project

Work in small steps. After each step run the typecheck and the test suite, and
commit.

1. **Group by feature.** Move type-based folders (`src/components/orders-*`,
   `src/hooks/useOrders*`) into `src/features/<group>/<feature>/`.
2. **One feature per entity.** Merge `order-create/`, `order-detail/` and
   similar into one `orders/` feature with a `pages/` folder.
3. **Containers become `index.tsx`.** Rename `<page>/<page>.tsx` and
   `<feature>/<feature>.tsx` to `index.tsx`; update route imports to the
   folder path.
4. **Page hooks.** Move each container's logic into `use-<page>-page.ts` (list:
   `use-list-page.ts`). The container keeps only JSX.
5. **Group hooks by role.** Move every hook that calls the server-state library
   into `hooks/query/`; filter state into `hooks/filter/`; dialog form state
   into `hooks/form/`.
6. **Apply ownership.** For every file at a feature root, list its importers
   and move it per section 6. Repeat until nothing moves — moving one file can
   leave another with a single consumer.
7. **Move tests with their sources.**
8. **Rename** files, then exported symbols, per section 12.
9. **Verify:** typecheck, lint, unit, integration and end-to-end tests, build.

Steps 3, 5 and 6 are mechanical and worth scripting:

1. parse every import in `src/` and resolve it to a file;
2. compute each file's new location (rename rules, or the deepest folder
   containing all its importers);
3. rewrite every import specifier against the new locations — relative stays
   relative, aliased stays aliased;
4. move the files and delete emptied folders;
5. run the typecheck.

---

## 17. Checklists

### New feature

- [ ] Endpoints, query keys and permissions added to the global constants.
- [ ] `types/types.ts` mirrors the API responses.
- [ ] `services/<feature>.service.ts` with verb-first functions.
- [ ] `hooks/query/use-list.ts` (+ details / mutations / lookups as needed).
- [ ] `components/<feature>-columns.tsx`, `hooks/<feature>-actions.ts`.
- [ ] `hooks/use-list-page.ts` and `index.tsx`.
- [ ] One folder per extra page under `pages/`, each with `index.tsx` and its page hook.
- [ ] Translations in every language, one root key.
- [ ] Route files import containers by folder; navigation entry registered.
- [ ] Tests beside every file; one end-to-end flow.

### New page in an existing feature

- [ ] `pages/<page>/index.tsx` — default-exported container, no other export.
- [ ] `pages/<page>/hooks/use-<page>-page.ts` — the only hook the container calls.
- [ ] Page-only hooks, services, types, validations and components inside the page folder.
- [ ] Nothing imported from a sibling page.
- [ ] Route file added; translations added.
- [ ] `pages/<page>/index.test.tsx`.

### Promoting to global

- [ ] A second feature needs it today (named in the PR).
- [ ] Destination picked from section 7.2.
- [ ] No imports from any feature; feature types and strings replaced by generic props or global keys.
- [ ] Renamed to what it does, not who used it first.
- [ ] Test moved beside it; translations moved to the global bundle in every language.
- [ ] Every import updated to the `@/` alias; old copy deleted, no re-export left behind.

### Code review

- [ ] Every new file is in the deepest folder that contains all its importers.
- [ ] Nothing under `src/` outside `features/` imports from a feature.
- [ ] No sideways imports between pages or features.
- [ ] Containers contain JSX and one page-hook call.
- [ ] Server-state hooks are in `hooks/query/`.
- [ ] File and symbol names follow section 12.
- [ ] Tests sit beside the files they cover.
- [ ] Test ids follow [test-ids.md](./test-ids.md).

---

## 18. Adapting to other stacks

The structure does not depend on the libraries in the templates.

| If you use                     | Keep                                       | Change                                                                                              |
| ------------------------------ | ------------------------------------------ | --------------------------------------------------------------------------------------------------- |
| React Router / Next.js / Remix | features, pages, ownership, hooks layout   | route files follow that router's conventions; they still only import containers by folder           |
| SWR / RTK Query / Apollo       | `hooks/query/` for every server-state hook | the hook bodies                                                                                     |
| Formik / native forms          | `validations/`, `hooks/form/`              | the form library calls                                                                              |
| Redux / MobX / Jotai           | `store/` for client state only             | the store implementation                                                                            |
| Vue / Svelte                   | the whole folder layout                    | `index.tsx` becomes `index.vue` / `+page.svelte`; hooks become composables (`use-<x>.ts`) or stores |
| No translations                | everything                                 | drop `locales/`                                                                                     |

---

## 19. FAQ

**The list page and the detail page both need the detail query. Where does it
go?**
Root `hooks/query/`. Anything the main page imports lives at the root.

**Only one component inside the detail page uses a helper. Does it get its own
file?**
If it is a few lines, keep it in the component's file as a non-exported
function. If it is reusable or tested on its own, put it in
`pages/detail/utils/`.

**A page grows to 20 components. Is that a problem?**
Group them in sub-folders of the page's `components/` (`components/tabs/`,
`components/sections/`). If a group has its own URL, it is a nested page.

**Two features share a type.**
Move it to `src/types/`. If the type belongs to one feature and the other only
reads it, the reader may import it from the owner's `types/types.ts` — but
that is a signal the shared part should be promoted.

**Where do cross-page wizards keep their state?**
In a small ephemeral store in the feature's `store/` folder, shaped
`{ value, setValue, clear }`, not persisted and not in the URL.

**Why `index.tsx` instead of `detail.tsx`?**
The folder already names the page. `index.tsx` lets routes import the folder
(`…/pages/detail`), keeps every container findable by the same name, and
removes a class of rename mistakes.

**Why not put all hooks in one `hooks/` folder?**
A detail page with a dozen tabs easily reaches twenty hooks. Grouping by role
(`query/`, `filter/`, `form/`) keeps the page hook visible at the top and makes
it obvious where a new hook goes.

---

## 20. Full example tree

One complete project, showing every rule at once: global folders, an auth
feature, a single-page feature, a full CRUD feature with a nested list, a
second feature that shares promoted code, the mirrored routes, and colocated
tests. Names are examples; the shape is the standard.

```text
my-app/
├── docs/
│   └── STRUCTURE.md                                  this document
├── e2e/                                              end-to-end specs
│   ├── fixtures/
│   │   └── app.ts                                    test fixtures: language/theme projects, API mocks
│   ├── a11y.spec.ts                                  accessibility gate over every page
│   ├── auth.spec.ts                                  sign in / sign out / guards
│   ├── orders.spec.ts                                list → filter → detail → edit flow
│   └── invoices.spec.ts
├── public/
│   ├── favicon.svg
│   └── robots.txt
├── scripts/
│   └── bundle-budget.ts
├── .env.example
├── package.json
├── tsconfig.json
├── vite.config.ts
├── playwright.config.ts
├── vitest.config.ts
└── src/
    │
    ├── main.tsx                                      app entry
    ├── router.tsx                                    router factory
    ├── env.ts                                        validated environment variables
    │
    ├── api/                                          ── GLOBAL: HTTP layer
    │   ├── client/
    │   │   ├── private.ts                            authenticated client (token, refresh, errors)
    │   │   └── public.ts                             unauthenticated client (login, refresh)
    │   └── error/
    │       ├── api-error.ts                          extract a human message from any error body
    │       └── types.ts
    │
    ├── constants/                                    ── GLOBAL: single source of truth
    │   ├── api.ts                                    endpoints.orders.list, endpoints.orders.detail(id) …
    │   ├── query-keys.ts                             qk.orders.all / list(params) / detail(id)
    │   ├── permissions.ts                            PERMS.orders.view / edit …
    │   └── enums.ts
    │
    ├── guards/
    │   └── route-guards.ts                           requireAuth / requireGuest / requirePermission
    │
    ├── components/                                   ── GLOBAL: UI used by 2+ features
    │   ├── ui/                                       primitives
    │   │   ├── button.tsx
    │   │   ├── button.test.tsx
    │   │   ├── input.tsx
    │   │   ├── select.tsx
    │   │   ├── dialog.tsx
    │   │   └── tabs.tsx
    │   ├── fields/                                   form field wrappers + read-only field
    │   │   ├── text-field.tsx
    │   │   ├── select-field.tsx
    │   │   ├── date-field.tsx
    │   │   └── field.tsx
    │   ├── table/
    │   │   ├── data-table.tsx
    │   │   ├── data-table-toolbar.tsx
    │   │   ├── data-table-pagination.tsx
    │   │   └── data-badge.tsx
    │   ├── wrapper/
    │   │   ├── loading-wrapper.tsx                   loading / error / empty / success
    │   │   └── loading-wrapper.test.tsx
    │   ├── dialog/
    │   │   └── confirm-dialog.tsx
    │   └── shared/                                   composed, promoted from a feature
    │       ├── date-range-filter.tsx                 promoted when invoices needed it too
    │       ├── date-range-filter.test.tsx
    │       ├── list-page-header.tsx
    │       └── status-filter.tsx
    │
    ├── hooks/                                        ── GLOBAL: hooks used by 2+ features
    │   ├── use-pagination.ts
    │   ├── use-pagination.test.ts
    │   ├── use-debounced-value.ts
    │   └── query/
    │       ├── use-current-user.ts
    │       └── use-customers-lookup.ts               lookup shared by orders + invoices
    │
    ├── services/
    │   ├── token.service.ts                          refresh / revoke
    │   └── lookups.service.ts                        shared lookup endpoints
    │
    ├── store/                                        ── GLOBAL: client state only
    │   ├── auth-store.ts                             session + tokens (persisted)
    │   ├── permission-store.ts
    │   └── ui-store.ts                               theme, table density …
    │
    ├── context/
    │   ├── query-provider.tsx
    │   └── theme-provider.tsx
    │
    ├── lib/                                          ── GLOBAL: third-party wrappers
    │   ├── i18n/
    │   │   └── i18n.ts                               init + loadFeatureLocale()
    │   ├── icons.tsx                                 the only icon source
    │   ├── jwt.ts
    │   └── utils.ts                                  cn()
    │
    ├── types/                                        ── GLOBAL types
    │   ├── table.ts                                  Column<T>, ServerPagination
    │   ├── lookup.ts                                 LookupOption
    │   └── auth.ts
    │
    ├── utils/                                        ── GLOBAL pure helpers
    │   ├── format.ts                                 formatDate, formatNumber ('—' when empty)
    │   ├── format.test.ts
    │   └── money.ts
    │
    ├── validations/
    │   └── common.ts                                 email / phone / password rules
    │
    ├── locales/                                      ── GLOBAL translations
    │   ├── en.json                                   common.*, nav.*, errorPages.*, table.*
    │   └── ar.json
    │
    ├── style/
    │   ├── styles.css                                design tokens + ramps
    │   ├── button.css
    │   └── badge.css
    │
    ├── test/                                         ── test infrastructure
    │   ├── setup.ts
    │   ├── render.tsx                                renderWithProviders / renderWithRouter
    │   ├── i18n.ts
    │   ├── msw/
    │   │   ├── server.ts
    │   │   └── handlers.ts
    │   └── fixtures/
    │       └── auth.ts                               signIn(), makeJwt()
    │
    ├── layout/                                       ── one shell per route group
    │   ├── auth/
    │   │   ├── index.tsx                             AuthLayout (split screen)
    │   │   └── components/
    │   │       ├── auth-brand-panel.tsx
    │   │       └── auth-language-switcher.tsx
    │   └── dashboard/
    │       ├── index.tsx                             DashboardLayout
    │       ├── components/
    │       │   ├── header.tsx
    │       │   └── sidebar.tsx
    │       ├── hooks/
    │       │   └── use-sidebar.ts
    │       └── config/
    │           └── nav-config.ts                     nav items + permissions, never in JSX
    │
    ├── features/                                     ══ FEATURES ══
    │   │
    │   ├── auth/                                     pairs with routes/_auth/
    │   │   ├── login/                                single-page feature
    │   │   │   ├── index.tsx                         LoginContainer
    │   │   │   ├── index.test.tsx
    │   │   │   ├── hooks/
    │   │   │   │   ├── use-login-page.ts             form + submit orchestration
    │   │   │   │   └── query/
    │   │   │   │       └── use-login.ts              the sign-in mutation
    │   │   │   ├── services/
    │   │   │   │   └── login.service.ts
    │   │   │   ├── validations/
    │   │   │   │   ├── validations.ts
    │   │   │   │   └── validations.test.ts
    │   │   │   └── locales/{en,ar}.json
    │   │   └── forgot-password/
    │   │       ├── index.tsx
    │   │       ├── hooks/use-forgot-password-page.ts
    │   │       └── locales/{en,ar}.json
    │   │
    │   └── dashboard/                                pairs with routes/_dashboard/
    │       │
    │       ├── home/                                 ── single-page feature: no pages/
    │       │   ├── index.tsx                         HomeContainer
    │       │   ├── index.test.tsx
    │       │   ├── components/
    │       │   │   ├── overview-stat-card.tsx
    │       │   │   └── recent-orders-table.tsx
    │       │   ├── hooks/
    │       │   │   ├── use-home-page.ts
    │       │   │   └── query/use-overview.ts
    │       │   ├── services/overview.service.ts
    │       │   ├── types/types.ts
    │       │   └── locales/{en,ar}.json
    │       │
    │       ├── orders/                               ── full feature with nested pages
    │       │   │
    │       │   ├── index.tsx                         OrdersListContainer          →  /orders
    │       │   ├── index.test.tsx                    integration: the list page
    │       │   │
    │       │   ├── components/                       used by the LIST page only
    │       │   │   ├── order-columns.tsx             getOrderColumns({ t, onEdit })
    │       │   │   ├── order-columns.test.tsx
    │       │   │   ├── order-stat-card.tsx
    │       │   │   ├── orders-toolbar.tsx
    │       │   │   └── dialog/
    │       │   │       └── cancel-order-dialog.tsx   opened from a row action
    │       │   │
    │       │   ├── hooks/
    │       │   │   ├── use-list-page.ts              THE list orchestration hook
    │       │   │   ├── use-list-page.test.ts
    │       │   │   ├── order-actions.ts              canEditOrder / getOrderRowActions (pure)
    │       │   │   ├── order-actions.test.ts
    │       │   │   ├── query/
    │       │   │   │   ├── use-list.ts               useOrdersList / useOrder
    │       │   │   │   ├── use-list.test.ts
    │       │   │   │   ├── use-order-mutations.ts    create / update / cancel (list + pages use them)
    │       │   │   │   └── use-order-lookups.ts      customers, warehouses …
    │       │   │   ├── filter/
    │       │   │   │   ├── use-orders-filters.ts     values, setFilter, reset, listParams
    │       │   │   │   └── use-orders-filter-fields.ts
    │       │   │   └── form/
    │       │   │       └── use-cancel-order-dialog.ts
    │       │   │
    │       │   ├── services/
    │       │   │   └── orders.service.ts             fetchOrders / fetchOrder / createOrder …
    │       │   ├── types/
    │       │   │   └── types.ts                      OrderRow / OrderDetail / ListParams / Payloads
    │       │   ├── utils/
    │       │   │   └── tones.ts                      ORDER_STATUS_TONE (list + detail read it)
    │       │   ├── store/
    │       │   │   └── order-draft-store.ts          ephemeral wizard hand-off (optional)
    │       │   ├── locales/
    │       │   │   ├── en.json                       one "orders" namespace for EVERY page below
    │       │   │   └── ar.json
    │       │   │
    │       │   └── pages/                            ══ every other page of this feature ══
    │       │       │
    │       │       ├── components/                   shared by 2+ pages, NOT the list
    │       │       │   └── address-block.tsx         used by detail + print
    │       │       ├── validations/
    │       │       │   └── validations.ts            base order schema: create + edit extend it
    │       │       ├── types/
    │       │       │   └── types.ts                  form-facing payload types
    │       │       │
    │       │       ├── create/                                                    →  /orders/new
    │       │       │   ├── index.tsx                 OrderCreateContainer
    │       │       │   ├── index.test.tsx
    │       │       │   ├── hooks/
    │       │       │   │   └── use-create-page.ts    form + submit (calls useCreateOrder)
    │       │       │   ├── components/
    │       │       │   │   ├── customer-section.tsx
    │       │       │   │   ├── items-section.tsx
    │       │       │   │   └── summary-section.tsx
    │       │       │   └── validations/
    │       │       │       └── validations.ts        create-only extensions + defaults
    │       │       │
    │       │       ├── detail/                                                    →  /orders/:orderId
    │       │       │   ├── index.tsx                 OrderDetailContainer
    │       │       │   ├── index.test.tsx
    │       │       │   ├── hooks/
    │       │       │   │   ├── use-detail-page.ts    THE detail orchestration hook
    │       │       │   │   └── query/
    │       │       │   │       ├── use-order-history.ts       detail-only query
    │       │       │   │       └── use-order-documents.ts
    │       │       │   ├── services/
    │       │       │   │   └── order-documents.service.ts     detail-only service
    │       │       │   ├── components/
    │       │       │   │   ├── order-summary.tsx
    │       │       │   │   ├── order-summary.test.tsx
    │       │       │   │   └── tabs/
    │       │       │   │       ├── items-tab.tsx
    │       │       │   │       ├── history-tab.tsx
    │       │       │   │       └── documents-tab.tsx
    │       │       │   └── utils/
    │       │       │       └── tones.ts              detail-only tone map
    │       │       │
    │       │       ├── edit/                                                      →  /orders/:orderId/edit
    │       │       │   ├── index.tsx                 OrderEditContainer
    │       │       │   ├── hooks/
    │       │       │   │   └── use-edit-page.ts
    │       │       │   └── components/
    │       │       │       └── order-form.tsx
    │       │       │
    │       │       ├── print/                                                     →  /orders/:orderId/print
    │       │       │   ├── index.tsx                 OrderPrintContainer
    │       │       │   └── hooks/use-print-page.ts
    │       │       │
    │       │       └── returns/                      ══ NESTED LIST: same shape again ══
    │       │           │                                                          →  /orders/returns
    │       │           ├── index.tsx                 ReturnsListContainer
    │       │           ├── index.test.tsx
    │       │           ├── components/
    │       │           │   └── return-columns.tsx
    │       │           ├── hooks/
    │       │           │   ├── use-returns-page.ts
    │       │           │   ├── return-actions.ts
    │       │           │   └── query/
    │       │           │       ├── use-returns-list.ts
    │       │           │       └── use-return-mutations.ts
    │       │           ├── services/
    │       │           │   └── returns.service.ts
    │       │           ├── types/
    │       │           │   └── types.ts
    │       │           │
    │       │           ├── create/                                                →  /orders/returns/new
    │       │           │   ├── index.tsx             ReturnCreateContainer
    │       │           │   ├── hooks/use-create-page.ts
    │       │           │   ├── components/return-form.tsx
    │       │           │   └── validations/validations.ts
    │       │           │
    │       │           └── detail/                                                →  /orders/returns/:returnId
    │       │               ├── index.tsx             ReturnDetailContainer
    │       │               ├── hooks/
    │       │               │   ├── use-detail-page.ts
    │       │               │   └── query/use-return-details.ts
    │       │               └── components/
    │       │                   └── return-summary.tsx
    │       │
    │       ├── invoices/                             ── second feature; reuses promoted code
    │       │   ├── index.tsx                         InvoicesListContainer        →  /invoices
    │       │   ├── components/invoice-columns.tsx
    │       │   ├── hooks/
    │       │   │   ├── use-list-page.ts              imports @/components/shared/date-range-filter
    │       │   │   ├── invoice-actions.ts
    │       │   │   ├── query/use-list.ts
    │       │   │   └── filter/use-invoices-filters.ts
    │       │   ├── services/invoices.service.ts
    │       │   ├── types/types.ts
    │       │   ├── locales/{en,ar}.json
    │       │   └── pages/
    │       │       └── detail/                                                    →  /invoices/:invoiceId
    │       │           ├── index.tsx
    │       │           └── hooks/use-detail-page.ts
    │       │
    │       ├── users/                                ── feature whose pages are sibling lists
    │       │   ├── index.tsx                         UsersListContainer           →  /users
    │       │   ├── components/user-columns.tsx
    │       │   ├── hooks/
    │       │   │   ├── use-users-page.ts
    │       │   │   └── query/use-app-users.ts
    │       │   ├── services/users.service.ts
    │       │   ├── types/types.ts
    │       │   ├── locales/{en,ar}.json
    │       │   └── pages/
    │       │       ├── roles/                                                     →  /users/roles
    │       │       │   ├── index.tsx                 RolesListContainer
    │       │       │   ├── components/
    │       │       │   │   ├── role-card.tsx
    │       │       │   │   └── create-role-dialog.tsx
    │       │       │   ├── hooks/
    │       │       │   │   ├── use-roles-page.ts
    │       │       │   │   └── form/use-role-form-dialog.ts
    │       │       │   └── validations/validations.ts
    │       │       └── role-permissions/                                          →  /users/roles/:roleId
    │       │           ├── index.tsx                 RolePermissionsContainer
    │       │           ├── components/edit-scope-dialog.tsx
    │       │           └── hooks/use-role-permissions-page.ts
    │       │
    │       └── settings/                             ── single-page feature
    │           ├── index.tsx                         SettingsContainer            →  /settings
    │           ├── components/
    │           │   └── general-card.tsx
    │           ├── hooks/
    │           │   ├── use-settings-page.ts
    │           │   └── query/use-settings.ts
    │           ├── services/settings.service.ts
    │           └── locales/{en,ar}.json
    │
    ├── features/fallback/                            error pages (401 / 403 / 404 / 500)
    │   ├── 404/index.tsx
    │   └── 500/index.tsx
    │
    └── routes/                                       ══ ROUTES mirror the URLs ══
        ├── __root.tsx                                providers + <html lang dir> + error boundary
        │
        ├── (errors)/                                 pathless group
        │   ├── 401.tsx
        │   ├── 403.tsx
        │   └── 404.tsx
        │
        ├── _auth/                                    guest-only group
        │   ├── route.tsx                             requireGuest + AuthLayout
        │   ├── login/index.tsx                       → @/features/auth/login
        │   └── forgot-password/index.tsx             → @/features/auth/forgot-password
        │
        └── _dashboard/                               authenticated group
            ├── route.tsx                             requireAuth + DashboardLayout
            ├── index.tsx                             /                → features/dashboard/home
            ├── settings/index.tsx                    /settings        → …/settings
            │
            ├── orders/
            │   ├── index.tsx                         /orders                     → …/orders
            │   ├── new.tsx                           /orders/new                 → …/orders/pages/create
            │   ├── $orderId/
            │   │   ├── index.tsx                     /orders/:orderId            → …/orders/pages/detail
            │   │   ├── edit.tsx                      /orders/:orderId/edit       → …/orders/pages/edit
            │   │   └── print.tsx                     /orders/:orderId/print      → …/orders/pages/print
            │   └── returns/
            │       ├── index.tsx                     /orders/returns             → …/orders/pages/returns
            │       ├── new.tsx                       /orders/returns/new         → …/orders/pages/returns/create
            │       └── $returnId.tsx                 /orders/returns/:returnId   → …/orders/pages/returns/detail
            │
            ├── invoices/
            │   ├── index.tsx                         /invoices                   → …/invoices
            │   └── $invoiceId.tsx                    /invoices/:invoiceId        → …/invoices/pages/detail
            │
            └── users/
                ├── index.tsx                         /users                      → …/users
                └── roles/
                    ├── index.tsx                     /users/roles                → …/users/pages/roles
                    └── $roleId.tsx                   /users/roles/:roleId        → …/users/pages/role-permissions
```

### What the tree shows

| Rule                                    | Where to see it                                                                                     |
| --------------------------------------- | --------------------------------------------------------------------------------------------------- |
| The feature root is the main page       | `orders/index.tsx` with `components/`, `hooks/`, `services/` for the list only                      |
| Every other page owns a folder          | `orders/pages/create`, `detail`, `edit`, `print` — each with its own hooks and components           |
| Page-only code stays in the page        | `pages/detail/hooks/query/use-order-history.ts`, `pages/detail/services/order-documents.service.ts` |
| Sibling pages share one level up        | `pages/components/address-block.tsx`, `pages/validations/validations.ts`                            |
| Pages nest                              | `orders/pages/returns/` with its own `create/` and `detail/`                                        |
| Hooks grouped by role                   | `hooks/query/`, `hooks/filter/`, `hooks/form/`, with the page hook at the root                      |
| Promote on the second use               | `src/components/shared/date-range-filter.tsx`, used by orders and invoices                          |
| Single-page features have no `pages/`   | `home/`, `settings/`, `auth/login/`                                                                 |
| One locale bundle per feature           | `orders/locales/{en,ar}.json` covers every order page                                               |
| Routes mirror URLs and import by folder | `routes/_dashboard/orders/$orderId/edit.tsx` → `…/orders/pages/edit`                                |
| Tests sit beside their source           | `order-actions.test.ts`, `pages/detail/index.test.tsx`, `order-summary.test.tsx`                    |
