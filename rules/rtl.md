# RTL Rules

This dashboard is RTL-only (Arabic UI). Design and code for RTL primarily — do not write LTR-first code and patch it with RTL overrides.

## Input Direction — `dir="auto"` for the value, locale for the placeholder

Every text input must follow the direction of what the user types: Arabic →
RTL, Latin/numbers (emails, phones, URLs, codes) → LTR. Never hardcode
`dir="ltr"` or `dir="rtl"` on an input — that fights the content.

**An empty input is the exception.** `dir="auto"` infers direction from
content, and an empty field has none — browsers fall back to LTR, which
left-aligns an Arabic placeholder. So a field with a placeholder needs _both_
answers: the locale's direction while empty, `auto` once there's a value.

This is handled centrally in the RHF wrappers, not in the primitive: the shared
`FormInput` (`src/shared/components/form/form-input.tsx`) watches its own field
and resolves `dir` to `i18n.dir()` while empty and `'auto'` once filled, so
**every input built with it gets both behaviours for free**. Pass an explicit
`dir` only for content that is always one script no matter what is typed
(phone numbers, codes) — that overrides the resolution entirely. Don't add
`text-start`/`text-left` to "fix" alignment; the resolved direction already
aligns the text.

An explicit `dir` pins the **value**, not the placeholder: the `Input`
primitive carries `rtl:placeholder-shown:[direction:rtl]`, so a `dir="ltr"`
number field still shows its Arabic placeholder right-to-left while empty, and
the first digit typed flips it back to `ltr`. Nothing to add per field. If you
reserve room for an adornment inside such a field, use a *physical* inset
(`pl-`/`pr-`) keyed to the locale — a logical one follows the input's changing
direction and jumps sides when the field empties (`PlainAmountInput` is the
precedent).

The bare `Input` primitive (`src/shared/components/ui/input.tsx`) sets **no**
`dir` of its own — an input dropped in directly just inherits the ambient
direction from `<html dir>`. That's correct for the placeholder but not for
the value, so prefer `FormInput` for anything the user types into.

Controls whose "placeholder" is really trigger text — `FormSelect`,
`FormDataSelect`, `FormDatePicker` — need nothing: they render a button, which
inherits `<html dir>` and is therefore already locale-correct.

When you add a new free-text control (a `Textarea`, a `contenteditable`, a
combobox text field), apply the same two-part rule. `ComboboxInput` in
`shared/components/form/form-data-combobox.tsx` is the existing precedent — it
uses `dir={i18n.dir()}` because its text is a search query in the UI language,
not free-form content.

## Logical Tailwind Utilities

Always use logical (direction-aware) utilities. Never use physical `left/right` utilities for layout — only for things that are genuinely visual (transforms, rotations).

| Don't                        | Do                           |
| ---------------------------- | ---------------------------- |
| `pl-4`, `pr-4`               | `ps-4`, `pe-4`               |
| `ml-2`, `mr-2`               | `ms-2`, `me-2`               |
| `left-0`, `right-0`          | `start-0`, `end-0`           |
| `text-left`, `text-right`    | `text-start`, `text-end`     |
| `border-l`, `border-r`       | `border-s`, `border-e`       |
| `rounded-l-*`, `rounded-r-*` | `rounded-s-*`, `rounded-e-*` |

## Pagination & Directional Icons

In RTL, "previous" is to the **right** and "next" is to the **left** (because reading flows right-to-left). Pick the icon that physically points the right way — don't ship `ChevronLeft` + `rtl:rotate-180`.

```tsx
// ✗ Wrong — LTR-first thinking patched with rotate
<Button aria-label="السابق"><ChevronLeft className="rtl:rotate-180" /></Button>

// ✓ Right — RTL-native
<Button aria-label="السابق"><ChevronRight /></Button>
<Button aria-label="التالي"><ChevronLeft /></Button>
```

For "back" arrows in headers (e.g. "عودة" / "الرجوع"), use `ArrowRight` — back in RTL points right.

Other directional icons follow the same logic: a "next step" chevron in a wizard points left; a row-action chevron in a table also points left (the user expects to move forward visually-leftward).

## Mixed-Direction Content

Some content stays LTR even inside an RTL UI — phone numbers, latin-script IDs, code snippets, URLs. Force LTR on those spans:

```tsx
<span dir="ltr" className="text-start tabular-nums">
  +1 555 010 0199
</span>
```

`tabular-nums` is helpful for numeric columns so digits align.

## Scrollbar Layout Shift

Don't let scrollbars cause horizontal layout shift when content size changes (e.g. search filters down a long list and the vertical scrollbar disappears). The project sets `scrollbar-gutter: stable` on `html` in `src/styles.css` to reserve scrollbar space permanently. If you add a new scrollable container that has the same issue, apply `scrollbar-gutter: stable` to it as well.
