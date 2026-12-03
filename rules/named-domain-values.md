# Named domain values

A literal that carries domain meaning (a wizard step index, an operator name, a
status, a mode) is declared once, with a name and a type, and imported
everywhere else. This applies when writing code and when reviewing it.

## 1. No bare domain literals

Do not compare against or assign a raw number or string whose meaning depends
on knowledge held elsewhere.

```ts
// Bad
const FIRST_UNLOCKABLE_STEP = 3;
const isReviewStep = activeStep === 2;
const isPropertyDetailsStep = activeStep === 5;

// Good
const FIRST_UNLOCKABLE_STEP = FOLDER_ENTRY_STEP.previousEntry;
const isReviewStep = activeStep === FOLDER_ENTRY_STEP.dataVerification;
const isPropertyDetailsStep = activeStep === FOLDER_ENTRY_STEP.propertyDetails;
```

The same applies to strings:

```ts
// Bad
value = comparison === '==' ? 'absent' : 'present';

// Good
value = PRESENCE_BY_NULL_COMPARISON[comparison];
```

Positional checks that mean exactly what they say are fine: `index === 0`,
`items.length - 1`, `rows.length === 1`.

## 2. One declaration per vocabulary

Declare the set once as an `as const` object or tuple in the owning
`constants/` folder. Derive its union in `types/` using `import type`; keep
runtime values out of `types/`. Derive any count from the set. Prefer `as const` over `enum`.

```ts
// Bad: the count is maintained by hand, apart from the list it describes
function useSteps() {
  return [{ label: t('…stepArchiveEntry') }, { label: t('…stepAttachFiles') } /* … */];
}
export const FOLDER_ENTRY_STEP_COUNT = 11;

// Good
export const FOLDER_ENTRY_STEP = {
  archiveEntry: 0,
  attachFiles: 1,
  dataVerification: 2,
  previousEntry: 3,
  // …
} as const;
export type FolderEntryStep =
  (typeof FOLDER_ENTRY_STEP)[keyof typeof FOLDER_ENTRY_STEP];
export const FOLDER_ENTRY_STEP_COUNT = Object.keys(FOLDER_ENTRY_STEP).length;
```

Never write the same list twice:

```ts
// Bad: repeated in the validator, the editor and the summary
const options = ['present', 'absent'];
['present', 'absent'].includes(row.value);

// Good
export const ATTACHMENT_PRESENCE = ['present', 'absent'] as const;
export type AttachmentPresence = (typeof ATTACHMENT_PRESENCE)[number];
```

## 3. Type the field, not just the constant

A prop, DTO field or state value that holds one of these values uses the
derived union, never `string` or `number`.

```ts
// Bad
interface ConditionRow {
  operator: string;
}
function FolderEntryHeader({ activeStep }: { activeStep: number }) {}

// Good
interface ConditionRow {
  operator: ConditionOperator;
}
function FolderEntryHeader({ activeStep }: { activeStep: FolderEntryStep }) {}
```

## 4. Translate between vocabularies with a typed lookup table

When one concept has several spellings (UI `notEquals`, API `not_equals`,
expression `!=`), map them with a `Record` checked by `satisfies`. Do not use a
ternary chain or an `if` ladder.

```ts
// Bad
const operator =
  rule.operator === 'greater_than'
    ? '>'
    : rule.operator === 'less_than'
      ? '<'
      : rule.operator === 'not_equals'
        ? '!='
        : '==';

// Good
const EXPRESSION_OPERATOR = {
  equals: '==',
  not_equals: '!=',
  greater_than: '>',
  less_than: '<',
} as const satisfies Record<FieldRuleOperator, string>;

const operator = EXPRESSION_OPERATOR[rule.operator];
```

Adding a value to the union then fails to compile until the table is updated.

This also applies to two-value mappings. A binary ternary on a domain value
hides the second value in the `else`:

```ts
// Bad: anything that is not 'OR' becomes ' and '
expressions.join(group.match === 'OR' ? ' or ' : ' and ');

// Good
const JOIN_KEYWORD = {
  AND: ' and ',
  OR: ' or ',
} as const satisfies Record<ConditionGroup['match'], string>;

expressions.join(JOIN_KEYWORD[group.match]);
```

## 5. No catch-all branch that produces a valid value

The last arm of a mapping must not silently turn unknown input into a real
value. If a key can be missing (a `Partial` table, or untyped input), reject it
explicitly: throw, or return the existing validation error.

```ts
// Bad: 'before', 'after' and '' are all sent to the backend as 'equals'
operator:
  row.operator === 'greaterThan'
    ? 'greater_than'
    : row.operator === 'lessThan'
      ? 'less_than'
      : ['notEquals', 'notOn'].includes(row.operator)
        ? 'not_equals'
        : 'equals',

// Bad: an empty value becomes 'not_present'
operator: row.value === 'present' ? 'present' : 'not_present',

// Good
// `before` / `after` have no live equivalent, so they are absent on purpose.
const LIVE_OPERATOR: Partial<Record<ConditionOperator, FieldRuleOperator>> = {
  equals: 'equals',
  on: 'equals',
  notEquals: 'not_equals',
  notOn: 'not_equals',
  greaterThan: 'greater_than',
  lessThan: 'less_than',
};

const operator = LIVE_OPERATOR[row.operator];
if (!operator) {
  throw new Error('orders.conditionOperatorRequired');
}
```

A guard placed earlier does not make a catch-all safe. The mapping must be
correct on its own:

```ts
// Bad: the ternary means '!=' only because of the guard above it
if (!['==', '!='].includes(comparison)) {
  return null;
}
value = comparison === '==' ? 'absent' : 'present';

// Good: one table is both the guard and the mapping
if (!(comparison in PRESENCE_BY_NULL_COMPARISON)) {
  return null;
}
value = PRESENCE_BY_NULL_COMPARISON[comparison as NullComparison];
```

## 6. Parsers and serializers share one table

When two functions are inverses of each other, both read the same mapping, so
they cannot drift apart.

```ts
// Bad: two files, each encoding the rule by hand
value = comparison === '==' ? 'absent' : 'present'; // parser
return `${code} ${row.value === 'absent' ? '==' : '!='} null`; // serializer

// Good
/** `attachment == null` means absent, `attachment != null` means present. */
export const PRESENCE_BY_NULL_COMPARISON = {
  '==': 'absent',
  '!=': 'present',
} as const satisfies Record<string, AttachmentPresence>;
export type NullComparison = keyof typeof PRESENCE_BY_NULL_COMPARISON;

export const NULL_COMPARISON_BY_PRESENCE = {
  absent: '==',
  present: '!=',
} as const satisfies Record<AttachmentPresence, NullComparison>;
```

## 7. No nested ternaries

One ternary level at most. A chain that picks a value from a domain key is a
lookup table (rule 4). A chain that branches on shape or size is a sequence of
early returns.

```ts
// Bad
return expressions.length === 0
  ? null
  : expressions.length === 1
    ? expressions[0]
    : `(${expressions.join(group.match === 'OR' ? ' or ' : ' and ')})`;

// Good
if (expressions.length === 0) {
  return null;
}
if (expressions.length === 1) {
  return expressions[0];
}
return `(${expressions.join(JOIN_KEYWORD[group.match])})`;
```

The same goes for a ladder of type checks that selects a list:

```ts
// Bad
operators:
  source.source === 'attachment'
    ? ['equals']
    : source.type === 'Unsupported'
      ? []
      : source.type === 'Number'
        ? ['equals', 'notEquals', 'greaterThan', 'lessThan']
        : source.type === 'Date'
          ? ['on', 'notOn']
          : ['equals', 'notEquals'],

// Good
const LIVE_OPERATORS_BY_TYPE = {
  String: ['equals', 'notEquals'],
  Enum: ['equals', 'notEquals'],
  Bool: ['equals', 'notEquals'],
  Number: ['equals', 'notEquals', 'greaterThan', 'lessThan'],
  Date: ['on', 'notOn'],
  Unsupported: [],
} as const satisfies Record<ConditionSource['type'], readonly ConditionOperator[]>;

operators:
  source.source === 'attachment'
    ? ['equals']
    : LIVE_OPERATORS_BY_TYPE[source.type],
```

Test ids are always written inline and are not a value set; see
[test-ids.md](./test-ids.md).

## In code review

Flag each of these, and name the other files that repeat the same literal:

- a comparison or assignment using a bare domain literal
- the same list of literals written in more than one place
- a count or index constant maintained separately from the list it describes
- a `string` or `number` field that only ever holds values from a known set
- a ternary or `if` ladder converting one vocabulary into another, including
  two-value ones
- a final `else` / ternary arm that defaults unknown input to a valid value
- a mapping that is only correct because of a guard elsewhere
- a parser and a serializer that each encode the same rule by hand
- any ternary nested inside another ternary
