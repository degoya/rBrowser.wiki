# Flows

A **flow** is a short Playwright script in your project that rBrowser runs **in every view at
once**, each view with its own breakpoint: log in, fill the checkout, open the menu - and see in
one result which breakpoint broke. It uses the Node runtime and the Playwright that ship with
rBrowser; you install nothing.

## Write a flow

Flows live in `.rbrowser/flows/<name>.ts` (**Flows folder**, `automation.flows.dir`; it must stay
inside `.rbrowser/flows`). A flow is TypeScript **without imports**, written as a module: its
default export is an async function that gets what it needs in one object - so your project's
ESLint and TypeScript see no top-level `await` and no unknown name.

```ts
// @description Log in and land on the dashboard
// @views mobile,desktop
// @timeout 60000
export default async ({ page, view, expect, env, step }) => {
  await step('open', async () => {
    await page.goto(`${env}/login`);
  });
  await step('log in', async () => {
    await page.getByLabel('E-mail').fill('test@example.com');
    await page.getByRole('button', { name: 'Sign in' }).click();
  });
  await expect(page.getByRole('heading', { name: 'Dashboard' })).toBeVisible();
  if (view.width < 768) await expect(page.getByRole('button', { name: 'Menu' })).toBeVisible();
};
```

| Parameter | What it is |
| --- | --- |
| `page` | Playwright's `Page` of this view |
| `expect` | Playwright's `expect` |
| `view` | The view: `id`, `label`, `width`, `height`, `engine`, `breakpoint` |
| `env` | The active environment's URL, else the project's start URL |
| `step(name, fn)` | A named step; the result names the step that failed |

A file without `export default` - the statements at the top level, the five names as globals -
runs as well.

The head comments are optional: `@description` for the list, `@views` (view ids, breakpoint ids or
labels) to run in some views only, `@timeout` in milliseconds over **Flow timeout**,
`@storageState` to [log in first](#log-in-first).

### Log in first

`// @storageState state/admin.json` loads a login state file - one written by **Export the login
state of the active view's session** (`⌘ E W`, see
[Login state](sessions-and-environments#login-state)) - into the sessions of the flow's
views before it runs, so the flow starts logged in. The name is relative to `.rbrowser/out/`;
one outside it is refused. Only a flow file in the flows folder loads a login state: a recording
played from the recorder never does.

The recorder writes flows in this format for you: see [Recorder](recorder).

## Run a flow

| Keys | Command | What it does |
| --- | --- | --- |
| `⌘ F R` | `flows.run` | Choose a flow and run it in every view |
| `⌘ F A` | `flows.run_all` | Run every flow of the project, one after another |
| `⌘ F G` | `flows.run_all_visible` | Run every flow of the project in the views the grid shows |
| `⌘ F L` | `flows.rerun_last` | Run the last flow again |
| `⌘ F X` | `flows.cancel` | Stop the running flow and the flows of **Run all** still waiting |
| `⌘ F O` | `flows.open_results` | Open the folder with the last results |
| `⌘ F F` | `panels.flows` | Open the [Flows panel](#flows-panel) |
| `⌘ F D` | `flows.delete` | Open the [Flows panel](#flows-panel) to delete a flow there |

From the page: right-click in a view and open **Flows › Run flow** - the project's flows, **Run all
flows** and the **Flows panel**
([the page's context menu](grid-and-views#the-pages-context-menu)).

From a terminal, against the project's running rBrowser:

```powershell
rbrowser flow list
rbrowser flow run login --views mobile,desktop --json
```

`flow run` waits for the result and ends with exit code **1** when a view failed - usable in a
script or a pre-push hook. An AI agent uses the MCP tools `flow_list` and `flow_run`; the
`target` of `flow_run` is `"all"`, `"visible"`, a view id, a breakpoint id or a list of view ids
and breakpoint ids (an empty list or an unknown id is an error with the reason).

### While a flow runs

- Each view runs the flow on its own, all at once (**Views at once**, `automation.flows.parallel`,
  0 = all).
- **Sync is paused** for the views of the run, so no click happens twice; **Sync during a flow**
  (`automation.flows.syncDuringRun`) keeps it on.
- Every view gets its own internal connection; the flow sees only its view, and the view keeps
  its breakpoint's size and emulation.
- A run ends by itself: each view has **Timeout** (`automation.flows.timeoutMs`, 30 s; `// @timeout`
  in the flow overrides it) for every step of the flow. One action - a click, a fill, a wait for
  an element - waits at most **Action timeout** (`automation.flows.actionTimeoutMs`, 10 s, never
  longer than the flow's timeout) and then fails, naming the element it waited for; a page load
  may take the whole flow timeout. Raise it for a slow development server. A flow that runs out
  of time lists the step it was in as failed.
- A flow does not start while a [recording](recorder) takes steps: the recorder follows the
  active view's navigations, so the flow's would become the recording's steps. Stop or pause the
  recording first; `flow_run` and `recorder_play` answer `flows.recording` then. A paused
  recording takes no steps and lets a flow run.

### Views the layout hides

A flow drives the views' pages, and the browser holds back a page the layout hides, so a flow's
actions would wait in vain there. **Hidden views** (`automation.flows.hiddenViews`, Settings ›
Automation › Playwright and flows) decides what a run does:

- **Skip them and name them** (`skip`, the default) - the run plays in the views shown. A view a
  layout mode places out of sight (horizontal mode scrolls views away) is *Skipped* with the
  reason, and a notice says "Flow login did not run in tablet: the layout hides them." with a
  **Setting** button to **Hidden views**. A played recording whose views are all hidden is
  brought into sight instead - [Play](recorder#play), **Bring a recording into sight**
  (`automation.flows.revealRecording`, on); a flow file and views chosen by hand keep skipping.
- **Show a layout for the run** (`layout`) - while the layout shown hides views (focus mode, or
  views out of sight), the run switches to **Run layout** (`automation.flows.runLayout`, `grid`)
  first and waits a moment for the views' pages. The setting offers the layout modes - `grid`,
  `horizontal`, `split`, `canvas`, each over the preset shown - and the project's presets; a
  focus preset or an unknown id shows the grid. When the run ends, the layout before comes back,
  unless you chose another layout meanwhile. **Run all** switches once, for the whole series.

Breakpoints the flow (`// @views`) or the recording names that no view of the grid shows - in
focus mode, say - are listed in `result.json` (`skippedBreakpoints`) and get a notice of their
own: "Flow login did not run in mobile: no view of the grid shows them. Add a view of each to
run the flow there."

The grid and focus mode place no view out of sight: a view the canvas or the strip had out of
sight counts as shown again once you switch to either, and a recording made in focus mode plays in
the focused view.

A view the run names itself - **Run in** one view in the panel, `--views`, a view id as
`target` - always plays, hidden or not. A run left with no view to play fails
(`flows.no_views`); it never passes having played nothing.

## Flows panel

`⌘ F F` (`panels.flows`), or **Flows** in the panels' side bar, lists the project's flows with
their descriptions.

- **Run in**: **All views**, **Visible views** (the breakpoints the grid shows when the run
  starts), **Chosen breakpoints** (ticked in **Breakpoints**), or one view of the grid - **Run**
  next to a flow and **Run all** run there. The choice is the same as for the
  [checks](checks#run-the-checks); the panel remembers it, no setting holds it. **All
  views** leaves a flow its own `// @views`. A chosen breakpoint no view shows is not run, and a
  notice names it ("Not run: no view shows w1600.").
- **Run all** runs every flow of the flows folder, one after another. Two flows exported from the
  same recording therefore run the same steps twice in a row.
- While a flow runs, the panel's header has **Stop** (`flows.cancel`, `⌘ F X`): it ends the run
  and every flow of *Run all* still waiting; the views keep the page they reached. The panel shows
  every view of the run from its start - *Waiting*, *Running*, *Passed*, *Failed*, *Timed out* or
  *Skipped* (Firefox and WebKit views, a view without a page, a view the layout hides) - how
  long the run has been going ("Running for ..."), and with *Run all* the flows waiting after the
  one running ("Waiting after it: cart, search").
- **Run** and **Run all** wait until the run ends; the panel says so: "login is running. Stop it
  or wait for it to end before another flow runs."
- When *Run all* ends, one notice sums it up: how many flows ran, passed and failed, and which
  failed ("Run all ended: 3 of 3 flows ran, 2 passed, 1 failed (cart).").
- When a flow of *Run all* cannot start (a recording started in between, say), the queue ends
  with a status message that names the flow, why, and the flows that did not run: "Run all
  stopped: cart did not start (...). Not run: cart, search."
- The last result shows **Passed** or **Failed** and, per view, the status, the step and line
  where it failed, the message and the screenshot's file name. **Open folder** shows the result
  in the file manager, or the run's folder when the run ended before it wrote its result.
- The trash button next to a flow deletes its file from the flows folder. The panel asks first,
  in place of the button: "Delete the flow old? Its file goes and this cannot be undone; the
  other flows stay." - **Delete** or **Cancel** (Esc). A notice says when it is gone, and the
  list follows. The flow that runs now cannot be deleted; its button says so until the run ends.
  To delete at once without the question, switch off **Ask before deleting a flow**
  (`automation.flows.confirmDelete`). Deleting is the person's: no MCP tool deletes a flow.

A [recording](recorder#play) plays through the same runner without becoming a file; its
run shows here like any other. A flow saved from the recorder's export dialog lands in
`.rbrowser/flows/` and is listed here.

## Results

Each run writes `.rbrowser/out/flows/<runId>/result.json`: per view its status (`passed`,
`failed`, `timedOut` or `skipped`), the duration, the named steps and, for a failure, the message, the
step and the line. With **Screenshot on failure** (`automation.flows.screenshotOnFailure`, on) a
screenshot of each failed view lies beside it. A failed `expect` in one view fails only that view.
Flows run the same way in a project that lives in WSL (`\\wsl.localhost\...`). While a flow
runs, its temporary files and screenshots are kept on the local drive, in `flows-tmp\<runId>`
inside rBrowser's local folder (`%LOCALAPPDATA%\rBrowser`, or `data\local` beside a portable
rBrowser); when the run ends the screenshots are copied into the run's folder and the
temporary folder is removed. On macOS and Linux the temporary folder is
`~/.local/state/rBrowser/flows-tmp/<runId>`; on macOS flows run from the app bundle's own Node and
sidecar.

Every run that ends writes one line to rBrowser's log - passed, failed, skipped and the
duration - and each view that failed or timed out one warning with its label, breakpoint, the
step, the reason (its first line, addresses without their query) and whether the view was
hidden.

When the flow's process ends before it reports a view, that view fails with the process's exit
code and the first error line of its output, for example "the flow worker ended with 1 before
it reported: Error: ...". The full output is in rBrowser's log.

## Trust

A flow is code from the repository, so it runs only in a **trusted** project: the flows folder is
part of what [workspace trust](workspace-trust) hashes. An untrusted project lists its flows
but runs none, from any of the ways above. Deleting a flow in the Flows panel keeps a trusted
project trusted when nothing but that file changed in the protected folders; otherwise the trust
dialog asks again.

## Limits

- Firefox and WebKit windows are skipped for now; flows run in the Chromium views.
