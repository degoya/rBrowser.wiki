# Recorder

The recorder turns what you do in the grid into a test. Click, type and navigate as usual; rBrowser
records the steps once - from the synced events, so they hold for every breakpoint - and exports
them as a [flow](playwright-flows) or as a Playwright test with **one project per
breakpoint**.

## Record

| Keys | Command | What it does |
| --- | --- | --- |
| `⌘ F S` | `recorder.start` | Start recording |
| `⌘ F P` | `recorder.pause` | Pause, or resume |
| `⌘ F T` | `recorder.stop` | Stop and save |

While it runs, the toolbar shows **Recording (n)** with the number of steps; click it to pause.
Recording needs [sync](sync) on and the active view taking part in it - it is refused
otherwise, because the steps come from the synced events.

The recorder cleans up as it goes: one `fill` per field instead of every key, a hover only when it
opened what the next click hits (a menu; **Record menu hovers**, `automation.recorder.recordHover`,
on), scrolling only with **Record scrolling** (`automation.recorder.recordScroll`, off), and a
wait for the new URL after a click that navigates. A step that only some breakpoints could
replay - the burger menu exists only on mobile - is marked for those breakpoints (`onlyIn`).

The recording is saved as `.rbrowser/out/recordings/<name>.json` (**Recordings folder**,
`automation.recorder.dir`); an existing recording is never overwritten. The format is
`schema/recording.v1.json` in the repository.

## Secrets

Passwords are **never recorded**: a password field's value becomes a placeholder
`{{secret:<name>}}`, and its keys appear only as named keys (Enter, Tab), never as text. Add more
fields under **Secret fields** (`automation.recorder.secretFields`): a CSS path (`#otp`), a
`[data-testid="..."]` or the field's accessible name. An entry also names a URL query or fragment
parameter (a token in a link) whose value is recorded masked.

## Export

| Keys | Command | Writes |
| --- | --- | --- |
| `⌘ F W` | `recorder.export_flow` | A flow, `<name>.ts`, for `rbrowser flow run` |
| `⌘ F E` | `recorder.export_spec` | A Playwright test, `<name>.spec.ts`, with `playwright.config.ts` |

Each export goes into a new folder under `.rbrowser/out/exports/` (**Exports folder**,
`automation.recorderExport.dir`); nothing is overwritten. The `playwright.config.ts` (**Write
playwright.config.ts**, `automation.recorderExport.includeConfig`, on) has one project per
breakpoint with its viewport, pixel ratio, touch, user agent, locale and colour scheme, so

```bash
npx playwright test
```

runs the test in every breakpoint. Steps marked `onlyIn` run only in their projects.

- **Locators:** **Preferred locator** (`automation.recorderExport.locatorPreference`, `auto`)
  chooses between test id (`getByTestId`), role and name (`getByRole`), text (`getByText`) and the
  CSS path; `auto` takes the recorder's best one.
- **Secrets** in an export come from the environment: `{{secret:password}}` is read from the
  variable `RB_SECRET_PASSWORD`, and the test stops with a clear error when it is not set.
  Nothing secret is written to the files.

The export is done by the bundled plugin `recorder-export`. An AI agent records with
`recorder_start` and `recorder_stop` and exports with `recorder_export`.
