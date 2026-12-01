# Data-Fetching Rules

How server state is written, following [structure.md](./structure.md), which
says where the files live. Parts 1–7 are about what goes _inside_ those files;
part 8 covers pagination and lazy fetching.

A small `faq` feature is the smallest complete example: `api/faq.api.ts`,
`hooks/query/use-faq.ts`, `hooks/use-faq-page.ts`.

---

## 1. Three layers, in order

```
api/<domain>.api.ts     a plain async function that makes the request
hooks/query/use-<x>.ts  the useQuery / useMutation that calls it
hooks/use-<page>-page.ts   the page hook that calls those, and nothing else does
```

- **`api/`** exports free `async` functions named verb-first —
  `fetchServices`, `fetchService`, `createService`, `submitTransaction`. They
  call exactly one client from `shared/api/clients/`, type the call itself
  (`.get<ServiceListResponse>(…)`), unwrap the envelope, and return the
  payload every caller actually wants. No caching, no toasts, no React.
- **`hooks/query/`** wraps each of those in `useQuery`/`useMutation`. One
  concern per file; split once a file passes ~150 lines
  (`use-list.ts` → `use-<x>-details.ts` + `use-<x>-mutations.ts`).
- **The page hook** is the only thing a container calls.

> This replaces the old `queryOptions()`-factory-at-the-call-site convention.
> Code that still exports `xQuery()`/`xMutation` factories has not been
> migrated yet — migrate it when you touch it, don't copy it.

## 2. Query keys come from `qk`

Every key is defined once in `shared/constants/query-keys.ts`:

```ts
export const qk = {
  faq: {
    all: ["faq-categories"] as const,
    categories: () => ["faq-categories", "/v1/faq/categories", {}] as const,
  },
} as const;
```

A key is `[resourceName, urlPath, params]` — resource first so a feature's
keys sort together, the endpoint second so a cache entry says which request
produced it, params last so two calls to one endpoint stay distinct. `all` is
the prefix a mutation invalidates.

Never inline a raw array at a call site, and never define a second keys object
inside a feature — the whole point of one file is that a name cannot be
claimed twice (an app once had two different `orderKeys` before one file existed)
and that one feature can invalidate another's cache without importing its
internals.

## 3. `enabled` guards every dependent query

A query whose request needs a value that may not exist yet — an id from a
prior query, a selection, a token — sets `enabled: Boolean(thatValue)`. Never
let it fire with an empty required parameter and rely on the backend to
reject it.

## 4. Mutations

- `mutationFn` calls the `api/` function; nothing else.
- Invalidate in `onSuccess` at the hook, using `qk.<feature>.all` (plus
  `detail(id)` where it matters) — every caller needs that, so it does not
  belong at a call site.
- A side effect **every** consumer needs (persisting a token) belongs in the
  hook. A side effect only this screen needs (redirecting after _this_ form
  submits) goes at the call site via `mutate(values, { onSuccess })`.
- No toasts and no navigation inside `hooks/query/`. Those are the page hook's
  job.

## 5. Per-request auth

The request interceptor attaches the session token to everything. When one
call must carry a different token — the short-lived reset-password bearer
handed back mid-flow — pass it as an explicit header on that one call. Only
`setAuthTokens`/`clearAuthTokens` ever touch the store.

## 6. Comments

Every exported hook and api function carries a doc comment that explains the
non-obvious part: why a query is `enabled` on that particular value, why a
side effect lives here rather than at the call site, why a token is passed
explicitly. If the comment would restate the name, don't write it.

## 7. Imports

- Client: `@/shared/api/clients/<name>Api` (alias).
- Keys: `@/shared/constants/query-keys` (alias).
- Everything inside the same feature: relative (`../../api/faq.api`), so the
  feature stays movable.

## 8. Pagination and lazy fetching

These rules are mandatory for record lists, tables, filters, dropdowns, lookups
and label resolution. Existing code that downloads entire collections is not a
precedent.

### Page size

20 is this kit's default. If your project sets a different policy, change the
number here and in your named page-size constant, and keep the rest.

- Use **20 records per request** as the default and maximum page size. A smaller
  documented backend limit takes precedence.
- Set the limit explicitly on every paginated collection request. Do not rely
  on a server default or increase the size to 50, 100, or more for convenience.
- Reuse a named page-size constant from the owning constants module. If none
  exists, declare it there rather than scattering literal values through hooks.
- Use the parameter casing and pagination model documented by that endpoint:

  | API contract | Request limit | Next page |
  | --- | --- | --- |
  | Page number, snake_case | `page_size: 20` | Advance `page_number` |
  | Page number, PascalCase | `PageSize: 20` | Advance `PageNumber` |
  | Offset | `take: 20` | Advance `skip` |
  | Cursor | Documented limit parameter set to `20` | Use the returned cursor |

- The limit applies to the network request. Downloading hundreds of records and
  displaying `items.slice(0, 20)` does not satisfy it.
- Do not request many pages concurrently to work around the limit. Smaller
  requests do not make an eager download of the whole dataset acceptable.

### Fetch only when needed

- A table initially fetches its current page only. Fetch another page when the
  user changes pages or scrolls to the end of an infinite list.
- A dropdown or filter must not fetch its option list merely because the page,
  form, or closed dialog mounted. Enable the query when the control opens and
  its required parent selection and authentication are available.
- Fetch the first 20 dropdown options on open. Fetch the next page only when
  the user scrolls near the bottom or explicitly requests more.
- Allow only one next-page request in flight per list. Guard with
  `hasNextPage` and `!isFetchingNextPage`; prevent repeated requests from the
  same scroll event and deduplicate appended records by their stable IDs.
- Stop at the documented end of pagination. An empty page must stop loading.
  A repeated page or a page that makes no progress must stop and surface an
  error when the server still claims more results exist.
- Do not automatically drain all remaining pages, including from effects,
  recursive calls, loops, `Promise.all`, prefetching, or search callbacks.
- Closed controls must not initiate further pages. Reuse available results
  according to the resource's cache policy when reopened.

### Search and filters

- Use the endpoint's documented server search and filter parameters. Debounce
  text search by 300–400 ms and reset pagination when search or filters change.
- Include search, filters, parent IDs, and pagination in the query keys as
  appropriate. Prevent late results from an old search appearing in a new one.
- Changing a parent selection resets dependent options and their pagination.
- If server search is unavailable, filtering loaded options must not trigger
  downloading the rest of the catalog. Report that search covers loaded options
  only, or identify the missing backend search capability.

### Labels and selected values

- Prefer names already returned with list records and selected items.
- Reuse permitted cached data. Resolve missing labels only for the visible page
  or the selected value, using a documented batch endpoint when available.
  Bound label batches to at most 20 IDs; do not introduce a request per row.
- A selected-value lookup may run before the dropdown opens when its label is
  missing. It must resolve that selection without traversing the full catalog.
- Never load every reference record (organizations, types, categories) merely to build a name registry for a small visible table page.
- Preserve resource-specific rules. When a resource's own guideline forbids
  caching, a general cache recommendation cannot override it.

### APIs without pagination

- Check the actual endpoint contract before implementing pagination. Do not send
  invented paging parameters or assume that a server honors them.
- An unpaginated response cannot guarantee the 20-record network limit. Do not
  use it to fetch an entire record collection for a table or label registry.
  Identify the need for backend pagination instead.
- If a required lookup has only an unpaginated endpoint, document that backend
  limitation explicitly. Fetch it only on demand, avoid duplicate downloads,
  and reuse it only where caching is permitted. Revealing 20 cached options per
  scroll is UI batching; do not describe it as server pagination or claim it
  limits the response to 20 records.
- Confirm that a replacement API returns the required resource and fields.
  Do not invent an endpoint or silently fall back to a different service;
  report the missing backend capability.

### Verification before completing a fetching change

- Check that paginated requests explicitly send a limit of 20 or less.
- Check that mounting closed dropdowns does not request their option lists.
- Check that opening requests one page and scrolling requests only the next
  page, without duplicate or automatic requests for all subsequent pages.
- Check search debounce, pagination reset, selection labels, empty results,
  end-of-list behavior, errors, and retry without a request loop.
- Verify through relevant automated checks or network inspection. Report any
  backend limitation or unavailable browser verification honestly.
