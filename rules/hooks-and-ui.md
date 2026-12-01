# Logic in Hooks, UI in Components

A component file draws. A hook file decides. Keep the two apart so a screen's
behaviour can be read, tested and changed without wading through markup, and
its markup can be restyled without touching behaviour.

> Portable rule — written for React + TypeScript, independent of any one
> project. Related: [structure.md](./structure.md) (where the files go),
> [named-domain-values.md](./named-domain-values.md).

---

## 1. The split

| Kind of file                      | Holds                                                                         | Never holds                                                     |
| --------------------------------- | ----------------------------------------------------------------------------- | --------------------------------------------------------------- |
| **Container** (`index.tsx`)       | layout and JSX, and **exactly one** call to its orchestrating hook            | `useState`, `useEffect`, fetching, derived data, navigation     |
| **Presentational component**      | JSX driven by props; at most purely visual local state (a hover, an open accordion) | fetching, mutations, routing, business rules, toasts      |
| **Orchestrating hook** (`use-<screen>-page.ts`, `use-<tab>-tab.ts`, `use-<step>-step.ts`) | state, the queries and mutations the screen uses, derived values, callbacks, navigation, toasts | JSX |
| **Query hook** (`hooks/query/`)   | server-state hooks, cache options, request callbacks and cache invalidation                     | UI state, toasts, navigation                                    |
| **Role hooks** (`hooks/form/`, `hooks/filter/`) | dialog form state; filter values and list params                | fetching (filters), page navigation (forms)                     |
| **Pure helper** (`utils/`, `<x>-actions.ts`) | functions that take everything as arguments                        | hooks, JSX                                                      |
| **API function** (`api/`)         | one request: call the client, type it, unwrap the envelope                    | caching, toasts, React                                          |

## 2. Containers render, hooks think

```tsx
// ✗ the container decides
export default function OrdersListContainer() {
  const [page, setPage] = useState(1);
  const [search, setSearch] = useState("");
  const debounced = useDebouncedValue(search, 300);
  const orders = useOrdersList({ page, search: debounced });
  const navigate = useNavigate();
  const rows = orders.data?.items.map(toRow) ?? [];
  // … 150 lines of JSX mixed with the above
}

// ✓ the container draws what one hook hands it
export default function OrdersListContainer() {
  const page = useOrdersListPage();
  return (
    <OrdersGrid
      rows={page.rows}
      isLoading={page.isLoading}
      onOpen={page.openDetails}
    />
  );
}
```

- **One orchestrating hook per container.** `useTranslation()` for JSX labels
  is also allowed. Data hooks, permissions and state belong inside orchestration.
- **The hook returns one object** the JSX reads from (`page.rows`,
  `page.openDetails`) — never a tuple, never a dozen separate values.
- **Name what the screen does, not how.** `openDetails(row)`, not
  `handleClick`; `isEmpty`, not `data?.length === 0` in JSX.

## 3. Presentational components take props, emit callbacks

- Data comes **in** as props; intent goes **out** as `on<Event>` callbacks.
  The component never decides what happens next.
- A callback the component may not need is **optional** (`onEdit?:`), and the
  button it drives stays inert or hidden when it is absent — so one component
  serves several screens without a flag per screen.
- Purely visual state (a tooltip, an expanded row, a ref to a canvas) may stay
  local. Anything that changes *what* is shown, *what* is fetched or *where*
  the user goes moves to a hook.

## 4. What counts as logic

Move it out of the JSX file when it is any of these:

- **State** that outlives a single interaction, or that another piece reads.
- **Server data**: queries, mutations, invalidation, `enabled` guards.
- **Derivation**: mapping API rows to view models, filtering, sorting,
  grouping, formatting dates or money — a pure helper in `utils/`, called from
  the hook.
- **Rules**: who may do what (`canEdit(row)`), which actions a card offers,
  which step comes next.
- **Effects**: syncing with the URL, timers, debouncing, subscriptions.
- **Navigation and feedback**: `navigate(…)`, toasts, opening dialogs.

A ternary that picks between two pieces of markup is UI. A ternary that
decides a business outcome is logic.

## 5. Where the side effects go

| Side effect                                   | Lives in                                                |
| --------------------------------------------- | ------------------------------------------------------- |
| Cache invalidation every caller needs         | the query hook's `onSuccess`                            |
| A token or setting every caller must persist  | the query hook                                          |
| A redirect or toast only *this* screen wants  | the orchestrating hook, via `mutate(values, { onSuccess })` |
| Anything visual                               | the component                                           |

## 6. Size and splitting

- Split a hook file once it passes **~150 lines**, by concern (`use-x-list.ts`
  → `use-x-details.ts` + `use-x-mutations.ts`), never into arbitrary halves.
- A hook that grows a distinct concern (a draft-save flow, a scanner dialog's
  state) becomes its own hook that the orchestrating hook calls.
- Tabs and wizard steps each get **their own** hook. A page hook that holds
  every tab's state is a container in disguise.

## 7. Testing follows the split

Pure helpers get unit tests first — they hold the rules and need no rendering.
Hooks are tested through their helpers or with a hook renderer. Components are
the last and thinnest layer to test.

## 8. Review checklist

- [ ] Every container is JSX plus one orchestrating-hook call.
- [ ] No `useState` / `useEffect` / query hook directly in a container.
- [ ] No fetching, routing or toasts in a presentational component.
- [ ] Mapping and formatting live in pure helpers, not inline in JSX.
- [ ] Query hooks hold no UI state and fire no toasts or navigation.
- [ ] Each tab and step has its own hook.
