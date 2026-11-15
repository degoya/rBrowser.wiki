# Flows

A **flow** is a short Playwright script in your project that rBrowser runs **in every view at
once**, each view with its own breakpoint: log in, fill the checkout, open the menu - and see in
one result which breakpoint broke. It uses the Node runtime and the Playwright that ship with
rBrowser; you install nothing.

## Write a flow

Flows live in `.rbrowser/flows/<name>.ts` (**Flows folder**, `automation.flows.dir`; it must stay
inside `.rbrowser/flows`). A flow is TypeScript **without imports**: rBrowser injects what it
needs.

```ts
// @description Log in and land on the dashboard
// @views mobile,desktop
// @timeout 60000
await step('open', async () => {
  await page.goto(`${env}/login`);
});
await step('log in', async () => {
  await page.getByLabel('E-mail').fill('test@example.com');
  await page.getByRole('button', { name: 'Sign in' }).click();
});
await expect(page.getByRole('heading', { name: 'Dashboard' })).toBeVisible();
if (view.width < 768) await expect(page.getByRole('button', { name: 'Menu' })).toBeVisible();
```

| Global | What it is |
| --- | --- |
| `page` | Playwright's `Page` of this view |
| `expect` | Playwright's `expect` |
| `view` | The view: `id`, `label`, `width`, `height`, `engine`, `breakpoint` |
| `env` | The active environment's URL, else the project's start URL |
| `step(name, fn)` | A named step; the result names the step that failed |

The head comments are optional: `@description` for the list, `@views` (view ids, breakpoint ids or
labels) to run in some views only, `@timeout` in milliseconds over **Flow timeout**.

The recorder writes flows in this format for you: see [Recorder](recorder).

## Run a flow

| Keys | Command | What it does |
| --- | --- | --- |
| `⌘ F R` | `flows.run` | Choose a flow and run it in every view |
| `⌘ F A` | `flows.run_all` | Run every flow of the project, one after another |
| `⌘ F L` | `flows.rerun_last` | Run the last flow again |
| `⌘ F X` | `flows.cancel` | Cancel the running flow |
| `⌘ F O` | `flows.open_results` | Open the folder with the last results |

From a terminal, against the project's running rBrowser:

```powershell
rbrowser flow list
rbrowser flow run login --views mobile,desktop --json
```

`flow run` waits for the result and ends with exit code **1** when a view failed - usable in a
script or a pre-push hook. An AI agent uses the MCP tools `flow_list` and `flow_run`.

### While a flow runs

- Each view runs the flow on its own, all at once (**Views at once**, `automation.flows.parallel`,
  0 = all).
- **Sync is paused** for the views of the run, so no click happens twice; **Sync during a flow**
  (`automation.flows.syncDuringRun`) keeps it on.
- Every view gets its own internal connection; the flow sees only its view, and the view keeps
  its breakpoint's size and emulation.

## Results

Each run writes `.rbrowser/out/flows/<runId>/result.json`: per view its status (`passed`,
`failed`, `timedOut` or `skipped`), the duration, the named steps and, for a failure, the message, the
step and the line. With **Screenshot on failure** (`automation.flows.screenshotOnFailure`, on) a
screenshot of each failed view lies beside it. A failed `expect` in one view fails only that view.

## Trust

A flow is code from the repository, so it runs only in a **trusted** project: the flows folder is
part of what [workspace trust](workspace-trust) hashes. An untrusted project lists its flows
but runs none, from any of the ways above.

## Limits

- Firefox and WebKit windows are skipped for now; flows run in the Chromium views.
