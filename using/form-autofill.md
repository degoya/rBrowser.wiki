# Form autofill

Fill every form in every view at once - with plausible **valid** test data, or with
**deliberately invalid** data to see your validation messages at each breakpoint. All views get
the same data from one **seed**, so a run can be repeated. Autofill **never submits** a form.

| Keys | Command |
| --- | --- |
| `Ctrl+Shift+Space D F` | Fill the forms with valid values |
| `Ctrl+Shift+Space D N` | Fill the forms with invalid values |

## What it fills

Each field's kind comes from its control type, `autocomplete`, name, id, label and placeholder
(English and German words): e-mail, given and family name, username, street, postal code, city,
country, phone, URL, birthday and more. Valid values:

- follow **each view's locale**: German data for `de-*` (names, a five-digit postal code, a
  `+49` mobile number), American English otherwise;
- stay inside the field's `pattern`, `min`/`max`/`step` and length limits;
- for password fields, are always a generated password.

Checkboxes and radio buttons are clicked; file inputs are never touched. With **Skip hidden
fields** on (default), a field the view does not show is left alone, so each breakpoint fills what
it shows.

## Invalid values

**Invalid values** (`form-autofill.invalidStrategy`) decides how an invalid fill breaks the
fields:

| Strategy | What it does |
| --- | --- |
| `mixed` (default) | Per field one violation the browser checks |
| `empty` | Required fields left empty |
| `format` | A wrong format: an address without `@`, a value outside the pattern |
| `bounds` | Just outside `min`, `max` or `step` |
| `length` | One character over `maxlength` or under `minlength` (browsers flag it only for typed edits) |
| `chars` | Special characters, emoji and a very long word |

A field the strategy does not apply to gets a valid value.

## Profiles and seed

**Profiles** are test users with fixed values. Each has a name and its values by field kind
(`email`, `givenName`, `familyName`, `street`, `postalCode`, ...), field name or field id:

```json
{ "form-autofill": {
    "profiles": [ { "name": "Anna", "values": { "email": "anna@example.com", "givenName": "Anna" } } ],
    "activeProfile": "Anna" } }
```

In a valid fill the profile replaces the generated values of the fields it names; a password is
always generated, never taken from a profile.

**Seed** (`form-autofill.seed`): the same seed fills the same values. `0` (default) takes a new
seed for every fill; the panel and the MCP answer name the seed used, so you can repeat a run.

## The panel

The **Form autofill** panel (in the plugin panels, `Ctrl+Shift+Space X P`) has **Fill valid** (the
main button) and **Fill invalid** side by side. Their choices are folded under **Options** and stay
open across fills: **Invalid values** (the strategy, used by Fill invalid), **Profile** (used by
Fill valid), **Form** - a pick list of the forms the last fill found (**All forms**, each form by
its name), where you can still type a selector for another element - and **Seed** as a number
with **New seed** (empty: from the settings).

The results show **one row per field**, not a column per view: its label (shortened, the full
text in a tooltip), a red star for a required field, its kind as a badge and the value set -
**once**, when every view got the same. Where the views differ, or a field was skipped in some, a
badge says "differs in 2 views" and unfolds the **Values per view**. Fields that were skipped
(hidden, disabled, read-only, a file input) are grouped and folded per form ("6 fields skipped"),
each with its reason as a badge. A page with several forms gets a card per form, with whether it is
valid. Views that could not be filled are named once in the status line ("mobile: WebKit, not
filled."), never as a column. The status line also says what was done - "Filled 7 fields with
valid values in 8 views, seed 706559." - with **Copy the seed**. A submit the page tried during the
fill is cancelled and counted.

## Settings

Under **DevTools & Debugging › Form autofill** ([reference](settings#form-autofill)):
profiles, the profile used, invalid values, seed and skip hidden fields.

## MCP

`autofill_fill` fills the target views: `mode` (`valid` or `invalid`, required), optional
`selector`, `profile`, `seed` and `strategy`. It answers per view and field the detected kind,
the value, whether the field accepts it, how it was broken, and the form's validity; per view
also the page's forms (a selector and a name each, at most 50, to pass as `selector`), and per
field its form and whether it is required. See
[MCP tools](mcp-tools).

## Limits today

- **Chromium views only:** Firefox and WebKit views are reported as unsupported.
- **Values are set by script, not typed.** Autofill sets each value in the plugin's isolated world
  and sends `input` and `change` events, which the page sees as untrusted (`isTrusted` is false).
  Most frameworks react to them; a page that checks `isTrusted` does not. They are not
  [synchronised](sync) either - each view is filled on its own, from the same seed.
- Forms in cross-origin iframes are not filled; captchas are not solved.
