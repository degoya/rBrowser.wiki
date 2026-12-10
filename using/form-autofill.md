# Form autofill

Fill every form in every view at once - with plausible **valid** test data, or with
**deliberately invalid** data to see your validation messages at each breakpoint. All views get
the same data from one **seed**, so a run can be repeated. Autofill **never submits** a form.

| Keys | Command |
| --- | --- |
| `Ctrl+Shift+Space D F` | Fill the forms with valid values |
| `Ctrl+Shift+Space D N` | Fill the forms with invalid values |
| `Ctrl+Shift+Space D T` | Take the active view's form as a preset |

## What it fills

A fill runs for the form chosen in the panel's **Form** (or `selector` in `autofill_fill`).
Without one, it fills the page's fields except those of its navigation: fields in the header,
the navigation, menus and search (`<search>`, `role="search"`) are left alone, and so is a menu
toggle outside a form - a checkbox or button with `aria-controls`, `aria-expanded` or
`aria-haspopup` that opens a menu or a section. Which field has the focus does not matter.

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

### Fields a choice brings

Many forms show or enable fields only after a choice - a select that switches the fields below
it, a checkbox that enables a phone field. A fill sets the **control fields first** (selects,
radio buttons, checkboxes); after each one that changed, it waits until the page is quiet, then
reads the form again and fills the fields that appeared or became enabled (`disabled` and
`aria-disabled` ones included). Such a later **pass** sets only empty fields and never one it set
before; a field the page's script filled meanwhile stays as it is.

| Setting | Default | What it does |
| --- | --- | --- |
| **Wait after a choice (ms)** (`form-autofill.settleMilliseconds`) | 300 (0-2000) | How long the page must stay unchanged after a choice before the fill goes on; each wait ends after 3 seconds at the latest; 0 waits for nothing |
| **Passes for new fields** (`form-autofill.maxPasses`) | 3 (1-5) | How often one fill reads the form again for new fields; it stops earlier when a pass changes nothing |
| **Time for one fill (s)** (`form-autofill.fillBudgetSeconds`) | 30 (5-300) | The most time one fill takes in all, every view and pass together |

Past **Time for one fill** no further pass and no further view starts. The answer says so: the
fill ran out of time (`outOfTime`), a view stopped between passes is `stopped: deadline`, and a
view that did not start is `timeout` - the panel names it *not filled* with the reason.

### Consent boxes

A page often enables its submit button only once a privacy or terms box is ticked. With **Tick
consent boxes** (`form-autofill.tickConsent`, on) a valid fill ticks the checkboxes that ask for
consent - privacy, terms, GDPR - even when the page does not mark them required, so that button
becomes active. A newsletter or marketing box is never taken for a consent box, whatever else its
name says; it stays left to the seed. Off, consent boxes are left to the seed as well; a required
box is always ticked. Autofill still **never clicks a button and never submits**: an enabled
submit button stays for you to press.

During a [recording](recorder#record) the fields a fill changes become steps; a field that
already holds the value (a checkbox already checked, the same option, the same text) adds none,
so filling a form again with the same seed adds no steps. With **Record form autofill**
(`automation.recorder.recordAutofill`) off a fill adds no steps.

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
always generated, never taken from a profile. A fill with a profile that is neither in the
settings nor among the [presets](#presets-from-a-form) fails, and the panel's status line links to
the list: **Open the setting** opens **Settings › DevTools & Debugging › Form autofill ›
Profiles**.

**Seed** (`form-autofill.seed`): the same seed fills the same values. `0` (default) takes a new
seed for every fill; the panel and the MCP answer name the seed used, so you can repeat a run.

## Presets from a form

Fill a form by hand once, then keep its values as a **preset** and let autofill fill them again -
in every view, after a reload, tomorrow.

1. Fill the form in a Chromium view.
2. Right-click one of its fields and choose **Tools › Fill forms › Take form as preset** (or press
   `Ctrl+Shift+Space D T`, or **Take form as preset** in the Form autofill panel's header).
3. The panel opens with the form: the preset's **name** (the form's name, else the page's title),
   a **box per field** with the value it holds, and the fields that are **not taken**, each with
   its reason. Untick what you do not want and choose **Save preset**.

Which form is read: the one of the field you right-clicked (the right-click focuses it), else the
focused field's form, else the page's only form, else every field of the page. Each value is kept
by the field's **name**, else its **id** - the same keys a profile uses - so a field without
either cannot be taken.

**Never taken:**

- password fields, and fields whose `autocomplete`, name, id, label or placeholder look like a
  secret: password, token, CSRF, PIN, one-time code, CVV/CVC, card number;
- file inputs.

Their values never leave the page; the dialog lists them as *not taken* with the reason. When the
preset fills the form, a password field gets a generated password, as in every valid fill. Also
not taken: a list with several options chosen, a value over 1000 characters, a second field with
the same name.

**Hidden inputs** (`type=hidden`) are left out unless **Take hidden inputs**
(`form-autofill.captureHiddenInputs`, off by default) is on; then a preset takes them and a fill
sets them from it - never with a generated value. A hidden input named like a token is never
taken. A hidden input gets a value only by its own name or id, never by its kind.

**Using a preset:** the panel's **Profile** choice, always shown at the top of the panel, lists
**None**, then **Profiles from the settings**, then **Presets taken from forms**. With a profile or
preset chosen, a primary button beside the choice, **Fill with** *name*, fills every view with
valid values from it (the same fill as **Fill valid**); with **None** chosen it is not shown. A
preset you just saved is chosen at once, so **Fill with** *name* fills it next. The hint under
the choice says what the buttons take: "Fill valid fills with Checkout; Fill invalid uses no
profile." (with **None**: "Choose a profile or preset, then fill with it."). A preset works
like a profile in a valid fill - choose it in the panel, set it as **Profile used**
(`form-autofill.activeProfile`; the fill shortcuts and the page menu's Fill forms use this
setting), or pass it as `profile` to `autofill_fill`. Fields the preset does not name get generated values.

**Renaming and deleting a preset:** choose it in the **Profile** choice. The pencil (**Rename
preset**) opens a name box beside it - Enter or **Rename** keeps the new name, Esc or **Cancel**
leaves it; the name of another preset or of a settings profile is refused. The bin (**Delete
preset**) asks first, in place: "Delete the preset Checkout? Only this preset goes; the settings
profiles and the other presets stay." Settings profiles are edited in the settings, not here.

**Where presets live:** in the project, `.rbrowser/out/form-autofill/presets.json` (up to 50),
so saving needs an open project. A name that is already a preset is replaced after a warning in
the dialog; the name of a profile in the settings cannot be used. If the file was edited by hand
and does not read, nothing is saved over it: the dialog says so, and you fix or remove the file.

## The panel

The **Form autofill** panel (in the plugin panels, `Ctrl+Shift+Space X P`) has **Fill valid** (the
main button) and **Fill invalid** side by side; their tooltips name the profile ("Fill valid
values from Checkout" or "... without a profile", "Fill invalid values; no profile is used").
Below them, always in sight, the **Profile** used by Fill valid and **Fill with** *name*
([above](#presets-from-a-form)). The other choices are folded under **Options** and
stay open across fills: **Invalid values** (the strategy, used by Fill invalid), **Form** - a pick
list of the forms the last fill found (**All forms**, each form by its name), where you can still
type a selector for another element - and **Seed** as a number with **New seed** (empty: from the
settings).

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

**Take form as preset** in the header reads the active view's form and opens the preset dialog at
the top of the panel ([above](#presets-from-a-form)); Esc or **Cancel** closes it. After **Save
preset** the status line says "Saved the preset Checkout with 4 fields."

## Settings

Under **DevTools & Debugging › Form autofill** ([reference](settings#form-autofill)):
profiles, the profile used, invalid values, seed, skip hidden fields, take hidden inputs, the
wait after a choice, the passes for new fields, the time for one fill and tick consent boxes.

## MCP

`autofill_fill` fills the target views: `mode` (`valid` or `invalid`, required), optional
`selector`, `profile`, `seed` and `strategy`. It answers per view and field the detected kind,
the value, whether the field accepts it, how it was broken, and the form's validity; per view
also the `scope` it filled (`selector` or `page`), the page's forms (a selector and a name each, at most 50, to pass as `selector`), and per
field its form and whether it is required. Each view also names its `passes`; `outOfTime` says
the fill ran out of **Time for one fill**, a view's `stopped: deadline` or status `timeout`
where.

`autofill_capture` reads one form of one view (the target, else the active view; optional
`selector`) and answers its fields as preset entries - locator, label, kind, value - and the
fields not taken with their reason; it writes nothing. The values it takes go to the AI client
that called it; a secret's value never leaves the page. `autofill_save` stores a preset (`name`,
`values` by field name or id, `replace`) in the plugin's own file and nowhere else; a key that
names a secret is dropped. `autofill_presets` lists the stored presets with their values. `autofill_rename` (`name`, `to`) renames a
stored preset and `autofill_delete` (`name`) deletes one - in the plugin's own file only; neither
touches a settings profile. See
[MCP tools](mcp-tools).

## Limits today

- **Chromium views only:** Firefox and WebKit views are reported as unsupported.
- **Values are set by script, not typed.** Autofill sets each value in the plugin's isolated world
  and sends `input` and `change` events, which the page sees as untrusted (`isTrusted` is false).
  Most frameworks react to them; a page that checks `isTrusted` does not. They are not
  [synchronised](sync) either - each view is filled on its own, from the same seed.
- Forms in cross-origin iframes are not filled; captchas are not solved.
