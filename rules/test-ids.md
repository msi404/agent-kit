# Test ID Rules

Naming conventions for the attributes that tests use to find elements. There is
no formal standard for test ids; these rules follow the common practice of the
Testing Library and Playwright ecosystems.

## 1. A test id is the last resort

Query the way a user finds the element. Reach for a test id only when nothing
user-facing identifies it reliably.

| Order | Query | Use for |
| --- | --- | --- |
| 1 | Role and accessible name (`getByRole`) | buttons, links, headings, dialogs, form controls |
| 2 | Label (`getByLabelText`, `getByLabel`) | form fields |
| 3 | Visible text or placeholder | static content |
| 4 | Test id (`getByTestId`) | containers, rows, cards, charts, icons-only state, text that changes by language or data |

A control with no accessible name is an accessibility bug. Fix the name; don't
hide the bug behind a test id.

Never select by CSS class, DOM structure, XPath or a styling `id`.

## 2. One attribute

Use `data-testid` everywhere. It is the default for both Testing Library and
Playwright. A project that already uses another attribute keeps that one and
configures its tools (`testIdAttribute`); it never mixes two.

## 3. Format

Lowercase **kebab-case**, ASCII only:

```
<scope>-<element>[-<qualifier>]
```

| Part | Meaning | Examples |
| --- | --- | --- |
| `scope` | the feature, plus the page or dialog when it has one | `orders-list`, `order-detail`, `cancel-order-dialog` |
| `element` | what the thing is for, ending in its kind | `submit-button`, `status-badge`, `items-table` |
| `qualifier` | a state-independent variant or a record key | `primary-address`, `1042` |

```
✓ orders-list-table
✓ order-detail-status-badge
✓ cancel-order-dialog-confirm-button
✓ order-form-customer-name-input

✗ submitButton                  camelCase
✗ orders_list_table             snake_case
✗ button                        no scope, not unique
✗ btn-1                         abbreviation and position
✗ blue-large-button             styling
✗ save-changes                  copied from the label, no scope or kind
✗ div-wrapper-2                 DOM structure
```

### Element kinds

Use the same suffix for the same kind of element, spelled out in full:

`-button`, `-link`, `-input`, `-select`, `-checkbox`, `-form`, `-table`,
`-row`, `-cell`, `-list`, `-item`, `-card`, `-dialog`, `-tab`, `-panel`,
`-badge`, `-chart`, `-spinner`, `-empty-state`, `-error-state`

## 4. Names stay stable

A test id changes only when the element's purpose changes. It never encodes:

- translated or user-facing text, so one id works in every language and in RTL;
- position (`-left`, `-second`) or styling (color, size, class names);
- state. Keep one id and assert the state through ARIA or a data attribute:

```tsx
✗ <button data-testid={isSaving ? "order-form-saving-button" : "order-form-submit-button"}>

✓ <button data-testid="order-form-submit-button" aria-busy={isSaving}>
```

## 5. Repeated elements use a record key

Suffix with a stable domain id, never the array index. The record key is
inserted exactly as the backend sends it, so the kebab-case rule does not apply
to it. Children are named without the key and queried inside their row.

```tsx
✗ orders.map((order, index) => <tr data-testid={`orders-list-row-${index}`} />)

✓ orders.map((order) => (
    <tr key={order.id} data-testid={`orders-list-row-${order.id}`}>
      <td data-testid="orders-list-status-cell">…</td>
    </tr>
  ))
```

```ts
const row = screen.getByTestId("orders-list-row-1042");
within(row).getByTestId("orders-list-status-cell");
```

Never put personal or secret data (emails, phone numbers, national ids, tokens)
in a test id.

## 6. Shared components receive the id

A global or shared component never hardcodes a feature's id. It accepts one as a
prop, puts it on its root element and derives part ids from it. The prop is
named `testId` on your own components.

```tsx
interface DateRangeFilterProps {
  testId?: string;
}

export function DateRangeFilter({ testId }: DateRangeFilterProps) {
  return (
    <div data-testid={testId}>
      <input data-testid={testId && `${testId}-from-input`} />
      <input data-testid={testId && `${testId}-to-input`} />
    </div>
  );
}

// in the orders feature
<DateRangeFilter testId="orders-list-date-range" />
```

Without a `testId` the attributes are left out, never rendered as
`"undefined-from-input"`. A primitive that spreads its props onto the DOM node
takes `data-testid` directly.

## 7. Literals, uniqueness and use

- **Always write the id inline**, as a string or template literal on the
  element. Never move ids into a constants file, object or enum: like a
  translation key, a test id is not a [value set](./named-domain-values.md).
  Tests spell the same literal; if a project keeps page objects, its end-to-end
  tests spell it there.
- An id is unique among the elements rendered together, apart from the in-row
  children of section 5.
- Test ids are for tests only. Application code, styles and analytics never
  select by them.
- Add an id when a test needs it, not to every element in advance.
- Removing ids from production builds is optional. If a project does it, its
  end-to-end tests must run against a build that keeps them.
- Renaming an id means updating every test that uses it in the same change.

## Why

- Tests survive restyling, markup refactors, copy edits and translation.
- A predictable format lets a reader guess an id and trace it back to a screen.
- Role and label queries test accessibility for free; test ids don't.

## In code review

Flag each of these:

- a test id where a role or label query would work
- a CSS class, XPath or DOM-structure selector in a test
- an id that is not kebab-case or has no scope
- an id built from an array index, translated text, styling or state
- an id moved into a constants file, object or enum
- a shared component with a hardcoded feature id
- the same id on two unrelated elements
- personal or secret data in an id
- application code or styles selecting by a test id
