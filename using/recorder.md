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
| `⌘ F K` | `recorder.check` | Add a visible check for the element you click next |
| `⌘ F Y` | `recorder.play` | [Play](#play) the last recording in every view |
| `⌘ F V` | `panels.recorder` | Open the [Recorder panel](#recorder-panel) |
| `⌘ F M` | `recorder.delete` | Open the [Recorder panel](#recorder-panel) to delete a recording there |

While a recording runs, the toolbar shows **Recording (n)** with the number of steps, a
**pause/resume** button beside it and **Stop**, which saves the recording.
Recording needs [sync](sync) on and the active view taking part in it - it is refused
otherwise, because the steps come from the synced events.

A recording does not start or resume while a [flow](playwright-flows) runs (a played
recording included): its navigations would become the recording's steps. The recorder says which
flow runs and that stopping it (`⌘ F X`, `flows.cancel`) ends it; `recorder_start` answers `recorder.flow_running`.
The other way round, a flow does not start while a recording takes steps.

The recorder cleans up as it goes: one `fill` per field instead of every key, scrolling as one
step per container in a row (**Record scrolling**, `automation.recorder.recordScroll`, on), and a
wait for the new URL after a click that navigates. A checkbox, radio or switch is recorded as
*check* or *uncheck*, never as typed text. A click on a label that toggles its checkbox or radio
(a burger menu built from a label and a hidden checkbox, say) stays one *click* step; the box it
toggles is no step of its own.
A step that only some breakpoints could replay - the burger menu exists only on mobile - is
marked for those breakpoints (`onlyIn`); a view where the clicked element is not shown at all
(`display: none`) is left out of them. Every step keeps the time it happened at, which
[Play](#play) and the export use at the **As recorded** pace.

### Hovers

Which hovers become steps is **Record hovers** (`automation.recorder.recordHover`):

| Choice | What becomes a step |
| --- | --- |
| **Menu hovers** (`menu`, default) | Every hover on a menu entry where the pointer rests |
| **All that reveal the next click** (`all`) | The menu hovers, and a hover the recorder guesses revealed what the next click hits |
| **Off** (`off`) | No hover |

A menu entry is an entry whose hover opens a submenu (a top-level entry of a navigation, a
second-level entry with its own submenu, a button that is `aria-expanded`), or an entry inside an
open submenu or an ARIA menu, at any level. Its hover becomes a step once the pointer rests there
for **Menu hover dwell** (`automation.recorder.hoverDwellMs`, 250 ms, 0 to 5000), with or without
a click after it - so a recording made only of hovers keeps them, and Play opens the menus as you
did. Passing over an entry quicker is no step, and the pointer's way across the rest of the
page - headings, teasers - never is. A submenu that opens only after a short hover delay is still
recognised while the pointer stays on its entry, up to one second. When the pointer leaves the
page (to the browser's toolbar, say), the window loses the focus or the tab is hidden before the
dwell is over, there is no step.

A click into a dropdown that opens only while the pointer rests on its menu entry is also recorded
after a hover on that entry, taken at the moment you press the mouse button, unless the pointer
already rested on that menu: in a navigation (`nav`, `header`, a `navigation`, `menubar` or `menu`
role) or under an entry with `aria-haspopup`, the entry is the link or button of the outermost
item whose nested list or menu holds what you clicked. Where the pointer rests after a click is no
step. Hovers need **Sync hover** on, the hover taken at a click also **Sync clicks**.

### Pointer path

**Record the pointer path** (`automation.recorder.recordPointer`) keeps the pointer's way with the
step it leads to:

| Choice | Keeps the way to |
| --- | --- |
| **Menus** (`menu`, default) | Every menu hover, and a click into a menu or while a menu is open |
| **Every hover and click** (`all`) | Every hover step and every click |
| **Off** (`off`) | Nothing |

The way is sampled while you record - a point at least 8 px and 16 ms after the last one, at most
64 points of the last 10 seconds before the step - in CSS pixels of the view's viewport, with the
time of each point. The [Recorder panel](#recorder-panel) shows **Pointer path (N points)** beside
such a step.

[Play](#play) and the [export](#export) move the pointer along the way with `page.mouse.move`
before the step's action, so menus that close when the pointer leaves them, or open only after it
rests, behave as they did while you recorded. At **As recorded** the points keep their recorded
timing, taken from the step's pause, so the run takes no longer; at **Fast** the pointer passes
the same points without waits. The way is used only in a view of the size the step was recorded
in; in a view of another size the step goes straight to its element.

Hovers and the pointer path are taken in the view a recording records from, a Chromium or a
Firefox view; a WebKit view records neither.

### Form autofill

[Form autofill](form-autofill) (`Ctrl+Shift+Space D F` / `D N`, MCP `autofill_fill`) is
recorded too: every field a fill changes while a recording runs becomes a step with the value it
set - a field that already held the value adds none - text fields as *fill*, checkboxes as *check* or *uncheck*, the chosen radio as *check*,
selects as *select* - named the way a typed field is named. The steps run in the views the
autofill filled; a view that got another value (a German phone number in a `de-*` view) has its
own step for its breakpoint. Password fields and [Secret fields](#secrets) are recorded as
placeholders, as typed input is, so a flow exported from the recording, or Play, fills the form
with the same values. **Record form autofill** (`automation.recorder.recordAutofill`, on) off
leaves a fill out of the recording. Scripts of the page itself are never recorded - only what the
bundled Form autofill reports about its own fill.

You can also record from the page: right-click in a view and open **Flows › Recorder**
([the page's context menu](grid-and-views#the-pages-context-menu)):

| Entry | What it does |
| --- | --- |
| Start recording | Starts a recording with this view as the active one |
| Pause recording / Resume recording | While a recording runs |
| Stop recording | Stops and saves |
| Check: element visible | Adds a step that expects the element under the pointer to be visible |
| Check: text visible | Adds a step that expects the element to show the text it shows now |
| Wait for element | Adds a step that waits until the element is there |
| Play the last recording | [Plays](#play) the last recording in every view |
| Recorder panel | Opens the Recorder panel |

The checks are offered while a recording runs (paused too). The element is the one under the
pointer, found past rBrowser's own overlays as **Inspect element** finds it, and named with the
same selectors as a recorded click. A check runs only in the breakpoints whose page has the
element. `⌘ F K` (`recorder.check`) adds a visible check for the element you click next; the
status bar says "Click an element in the view to capture it." while it waits for the click.

The recording is saved as `.rbrowser/out/recordings/<name>.json` (**Recordings folder**,
`automation.recorder.dir`); an existing recording is never overwritten. A recording started
without a name is named by its start, `recording-YYYYMMDD-HHMMSS`, in local time, daylight saving
time included (UTC with **Time in file names**, `ui.fileNameTime`, Settings › General ›
Language). The format is
`schema/recording.v1.json` in the repository.

## Recorder panel

`⌘ F V` (`panels.recorder`), or **Recorder** in the panels' side bar, lists the project's
recordings, newest first. Pick one to see its steps: what each does, the element, the value and
the breakpoints it runs in (**Only in**). You can:

- name a step,
- change its value (a URL, typed text, a key, a checked text) - a password is never shown,
- move it up or down,
- delete it.

**Save** writes the recording back into its file; **Revert** reads it again. While no recording
runs, **Start recording** in the panel's header starts one; while one runs, **Stop recording**
stands there in its place, beside the recording's badge, and stops and saves it like the
toolbar's **Stop**.

The trash button next to a recording in the list deletes its file. The panel asks first, in
place of the button: "Delete the recording "old"? Its file goes and this cannot be undone; flows
exported from it stay." - **Delete** or **Cancel** (Esc). A notice says when it is gone, and the
list follows; a recording open in the panel closes with it. The recording being recorded (paused
too) and the one playing cannot be deleted; the button says why. **Ask before deleting a
recording** (`automation.recorder.confirmDelete`, on, Settings › Automation › Recorder) off
deletes at once. Deleting is the person's: no MCP tool deletes a recording.

### Edit a recording

The panel edits a recording step by step; everything stays a draft until **Save**, and
**Revert** reads the file again.

- **Add a step**: the **+** between two steps, **Add a step before the first** or **Add step** at
  the end (`⌘ F N` adds after the step in focus) opens a new step in place. Pick its kind -
  Navigation (go to), Interaction (click, double-click, hover, check, uncheck, scroll), Input
  (fill, select, press a key), Wait (for a URL, for an element, or a fixed time of at most
  10 s) and Assert (visible, text, value, URL) - and, where it acts on an element, **Pick in view**:
  click the element in the active view (Esc there stops picking). The step gets a locator as a
  recorded one does - role and name, text or CSS - which you can choose among and edit, and runs in
  the breakpoints whose page has the element.
- **Edit a step**: the pencil opens it - kind, name, element (**Pick again**), button and keys,
  value, **Pause before (ms)** and **Only in**. The pause is waited at the pace **As recorded**; an
  added step starts at **Pause of an added step** (`automation.recorder.insertedStepPauseMs`, 500,
  Settings › Automation › Recorder).
- **Skip a step**: **Skip this step** in the step's menu (`⌘ F B`) switches it off without deleting
  it - it is shown struck through with a **Skipped** badge; playing and every export pass over it.
- **Try**: the play button beside a step runs just that step in the active view (`⌘ F J`), from the
  draft, without saving.
- **Play from here** in the step's menu (`⌘ F H`) plays the recording from that step on.
- **Continue recording from here** (`⌘ F U`) plays the steps up to there quickly in the
  recording's views and then records; the new steps land after that step and the rest follows
  them. If a step on the way fails, nothing is recorded and the panel says which. Save or revert
  your changes first.

Choosing another recording while the draft has changes asks first: **Discard and open** or keep
editing. When the file changes on disk while the panel shows it - an agent edited it over MCP -
the panel reads it again; with unsaved changes it says so and **Save** waits until **Revert**.

Agents can add, change, skip, remove and try steps over MCP (`recorder_step_add`,
`recorder_step_update`, `recorder_step_toggle`, `recorder_step_remove`, `recorder_step_try`) and
continue or play from a step (`recorder_start` with `continueFrom`, `recorder_play` with
`fromStep`); the file is checked against `recording.v1` on every write. They cannot add or change
a secret fill, and no tool deletes a recording.

### While recording

While a recording runs, the panel lists its steps as soon as they are recorded:

- The header shows the recording's name with a **Live** badge and the number of steps so far.
- Each step shows as in a saved recording - its number, kind, element, name and value, the pause
  recorded before it (`+1.8 s`, at most 10 s) and, for a hover or click with the pointer's way,
  its [pointer path](#pointer-path). The list is read-only while recording.
- The newest step is marked and scrolled into sight. A step the recorder tidies afterwards - a
  field typed into further, a hover that gains its pointer path - changes in place.
- A panel opened during a recording shows every step recorded so far.

When the recording is saved, the panel opens it for editing, unless another recording there has
unsaved edits. **Show the steps while recording** (`automation.recorder.showLiveSteps`, on,
Settings › Automation › Recorder) off shows the steps once the recording is saved; switched off
during a recording, it only hides the list.

## Play

**Play** in the [Recorder panel](#recorder-panel) plays the recording you picked; `⌘ F Y`
(`recorder.play`) plays the last one, as do ≡ › Flows › Recorder and the page's context menu. The
recording runs in every view of the breakpoints it was recorded in (in all views when it names
none) - the same code the export writes as a flow, run by the
[flow runner](playwright-flows) without a file: nothing is written to `.rbrowser/flows/`.
Views the layout hides are skipped and named, or the run shows a layout of its own, as **Hidden
views** says ([Views the layout hides](playwright-flows#views-the-layout-hides)).

When the layout hides **every** view a recording would play in, Play brings the first one into
sight instead of failing:

- **Canvas** - the canvas centres on the view (one behind a docked panel, say).
- **Horizontal** - the strip scrolls to the view.
- **Focus mode** on another breakpoint - focus mode switches to the first Chromium breakpoint the
  recording names (by id or label).

A notice says so once a view of the run is shown: "Flow recording-20261119-155846: every view it
plays in was hidden in the layout, so 2000 px was brought into sight to play it." What Play
changed stays after the run. This holds for every play without views chosen by hand - **Play**,
`⌘ F Y`, `recorder_play` and **Rerun last** (`flows.rerun_last`) - while **Hidden views** is
**Skip them and name them**. A recording with a view in sight plays there and skips the hidden
ones. **Bring a recording into sight** (`automation.flows.revealRecording`, on, Settings ›
Automation › Playwright and flows) off makes such a play fail like any run with no view shown.

It is a flow run in everything else:

- it runs only in a [trusted workspace](workspace-trust), and one run at a time;
- the status bar says when it starts and how it ended, per view passed, failed or skipped;
- while it runs, the panel shows **<name> is running** and **Cancel** (`⌘ F X`, `flows.cancel`);
- its result is the run's `result.json` under `.rbrowser/out/flows/<run>/`, shown in the
  [Flows panel](playwright-flows) like every flow run's; `⌘ F L` (`flows.rerun_last`)
  plays it again.

**Play** waits while a recording takes steps (stop it first; `recorder_play` answers
`flows.recording`), while the steps have unsaved edits (save or revert them) and while another
run goes on; its tooltip says which.

**Pace** - the choice beside **Play**:

| Pace | What it does |
| --- | --- |
| Fast | The steps back to back; each waits only for its element |
| As recorded | Before each step, the pause you took before it while recording - at most 10 seconds |

The choice starts at **Playback pace** (`automation.recorder.playbackPace`, `fast`), which also
decides how the [export](#export) waits. At **As recorded**:

- every step but the first waits at least **Least pause between steps**
  (`automation.recorder.minPauseMs`, 0 = the pauses as recorded), so what a click or a navigation
  does can be watched;
- a hover rests 500 ms before the step after it, taken from its own pause, so a menu opened by
  hovering is seen before the click into it;
- the pauses do not count against the [flow timeout](playwright-flows#while-a-flow-runs):
  the run's timeout grows by them, so a long recording is not cut off.

The panel shows each step's pause beside its kind, `+2.5 s`.

While the recording plays, the panel follows it: the number of the step a view runs is
highlighted (*Playing now*), a step that failed turns red with its reason below it (the first
line of the error), and the running step scrolls into sight. **Follow the playback**
(`automation.recorder.followPlayback`, on) off leaves the list where it is, to read or edit
another part while it plays - the steps are marked either way. When the run ends, the step each
failed view stopped at stays marked until the next **Play** or until you pick another recording.

An AI agent plays a recording with `recorder_play` (`recordingId`, `target`, `pace`, `wait`); it
answers the run's result, as `flow_run` does.

## Secrets

Passwords are **never recorded**: a password field's value becomes a placeholder
`{{secret:<name>}}`, and its keys appear only as named keys (Enter, Tab), never as text. Add more
fields under **Secret fields** (`automation.recorder.secretFields`): a CSS path (`#otp`), a
`[data-testid="..."]` or the field's accessible name. An entry also names a URL query or fragment
parameter (a token in a link) whose value is recorded masked. Secret-named parameters - tokens
and keys, passwords, session ids, `code`, `ticket`, `SAMLResponse`, signed-URL parameters such as
`X-Amz-Signature` - are always masked, the same list the log and the bug report use, and a user
name or password in an address (`https://user:pass@host/`) is never recorded, neither in a step
nor in an exported test's `baseURL`.

## Export

| Keys | Command | Writes |
| --- | --- | --- |
| `⌘ F W` | `recorder.export_flow` | A flow, `<name>.ts`, for `rbrowser flow run` |
| `⌘ F E` | `recorder.export_spec` | A Playwright test, `<name>.spec.ts`, with `playwright.config.ts` |

**Export** in the [Recorder panel](#recorder-panel) opens the export dialog: choose **Flow**,
**Playwright test** or **Both**, give the export a name, and read the code in the preview before
you save it. The export's name names the files; the description in the code and the test's
title name the recording it came from. **Copy** copies one file. **Save files**:

- puts the **flow** into `.rbrowser/flows/<name>.ts` - the dialog names the file -, where the
  [Flows panel](playwright-flows) lists it at once. When a flow of that name exists, tick
  **Replace the existing flow** first. Saving the flow keeps the
  [workspace trust](workspace-trust) for that one file: you made it here, so the project
  does not ask again for it (it asks when anything else in a protected folder changed too, or
  when the project was not trusted);
- puts the **Playwright test** into a new folder under `.rbrowser/out/exports/` (**Exports
  folder**, `automation.recorderExport.dir`); nothing there is overwritten;
- closes the dialog; the panel and the status bar say where the files went.

`⌘ F W` and `⌘ F E` (and `recorder_export`) write their files into a new folder under the
exports folder, never into `.rbrowser/flows/`; the status bar names the files they wrote. The
`playwright.config.ts` (**Write
playwright.config.ts**, `automation.recorderExport.includeConfig`, on) has one project per
breakpoint with its viewport, pixel ratio, touch, user agent, locale and colour scheme, so

```bash
npx playwright test
```

runs the test in every breakpoint. Steps marked `onlyIn` run only in their projects.

- **Navigation in some breakpoints:** when a click made only in some breakpoints (a link in a
  desktop dropdown, say) leads to a new page, the other breakpoints go to that address with
  `page.goto` before the URL is checked, as sync took their views along while you recorded.
- **Steps in a flow:** in the exported flow every step runs inside `step('Step <n>: <kind>', ...)`,
  so a run's result names the step that failed or ran out of time. The Playwright test keeps
  plain steps.
- **Checkboxes:** a checkbox or radio step is `check()` or `uncheck()`. A recording that typed
  into a checkbox gets `check()` for it; such a fill right before a check or uncheck of the same
  box is left out.
- **Locators:** **Preferred locator** (`automation.recorderExport.locatorPreference`, `auto`)
  chooses between test id (`getByTestId`), role and name (`getByRole`), text (`getByText`) and the
  CSS path; `auto` takes the recorder's best one. A role or text locator counts the matches a
  breakpoint shows: `.filter({ visible: true })`, then `.first()`, or `.nth(<n>)` when you
  clicked a later one of several visible matches (the fourth "Read more" of a row of cards stays
  the fourth). So the mobile view takes its burger menu's link and the desktop view the link in
  its navigation, and a name two elements share (a navigation link and a teaser) is no error.
  A text recorded with its element's tag takes the elements of that tag whose whole text it is,
  `locator('label').filter({ hasText: /^\s*Menu\s*$/ })`, so a click on a label whose text is
  visually hidden clicks the label, not the hidden span inside it.
  When the page showed the role and name (or the text) more than once at the moment you clicked -
  a hover menu's link and a link of the same name in the content - the recording keeps the
  nearest container that tells them apart: an ancestor with a stable id, or the page's only
  `header`, `nav`, `main`, `aside` or `footer`. The locator then looks inside it,
  `page.locator('#main-nav').getByRole('link', { name: 'Pricing', exact: true }).filter({ visible: true }).first()`,
  and waits for that element even while the menu is still closed. Without such a container the
  role or text locator keeps its index among the visible matches.
  Test ids and the CSS path name the element as recorded.
- **Secrets** in an export come from the environment: `{{secret:password}}` is read from the
  variable `RB_SECRET_PASSWORD`, and the test stops with a clear error when it is not set.
  Nothing secret is written to the files.
- **Wait for element** is `await <locator>.waitFor();` in both exports.
- **Pace:** at **As recorded** (**Playback pace**, `automation.recorder.playbackPace`) each step
  with a pause before it gets `await page.waitForTimeout(<ms>);` below its comment, at most
  10 000 ms - the same pauses as [Play](#play), with **Least pause between steps** and the rest
  after a hover; at **Fast** there are none.
- **Pointer path:** a step with a [pointer path](#pointer-path) moves the pointer along it first,
  only in a view of the recorded size (`view.width` and `view.height` in the flow,
  `page.viewportSize()` in the test). At **As recorded**:

  ```ts
  await step('Step 4: hover', async () => {
    await page.waitForTimeout(1880);
    // Pointer path: 3 points, recorded at 1280x800.
    if (view.width === 1280 && view.height === 800) {
      for (const [x, y, wait] of [[12, 40, 0], [60, 18, 48], [96, 12, 72]]) {
        if (wait > 0) await page.waitForTimeout(wait);
        await page.mouse.move(x, y);
      }
    }
    await page.locator('#products').hover();
  });
  ```

The export is done by the bundled plugin `recorder-export`. An AI agent records with
`recorder_start` and `recorder_stop`, plays with `recorder_play` and exports with
`recorder_export`.
