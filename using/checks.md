# Checks and findings

Every check in rBrowser - visual regression, accessibility, SEO, Lighthouse and more - reports into
**one list of findings**: what is wrong, how bad, on which page, in which breakpoints, and which
element. One run checks every view at once.

## Run the checks

| Keys | Command | What it does |
| --- | --- | --- |
| `⌘ K K` | `checks.run_all` | Run every check plugin in every view |
| `⌘ K 3` | `checks.run_visible` | Run every check plugin in the views the grid shows |
| `⌘ K Q` | `checks.cancel` | Cancel the check run in progress |
| `⌘ P F` | `panels.findings` | Show the Findings panel |

The **Findings panel** is the first entry of the [plugin panels](devtools-panels#where-the-panels-open),
floating or docked with them; it is no window of its own any more. It lists the last run: a
summary ("12 findings from 2 plugins", shown only once a run has finished), filters - a
checkbox per severity (error, warning, info) with its count, and a select each for the plugin and
the view (*All plugins*, *All views* first) - and the findings **grouped by rule**, each rule a
section that is open until you fold it. Per finding it shows its message, the breakpoints it
occurs in ("only in mobile, tablet") and a **Help** link to the rule's page. **Select a finding** and the
element is highlighted in every view where it occurs. **Run checks** in the panel starts a new
run.

**A check you start shows its result.** Running a check from the command palette, a menu (the
page's **Checks ›** entries included) or its shortcut - one check plugin such as "Validate the
HTML of every view" (`⌘ K V`), or a run of every check (`⌘ K K`, `⌘ K 3`) - opens the Findings
panel, unfolding docked panels that were folded to their rail or hidden; panels in their own
window open there. When a check plugin's command ends, the status bar names how many findings
this run found ("Validate the HTML of every view: 3 findings", "...: nothing found" for none). An
AI agent's `checks_run` leaves the panels as they are.

**Run in** beside it chooses the views of a run:

- **All views** - every view of the grid;
- **Visible views** - the views of the breakpoints the grid shows when the run starts, those the
  layout does not hide (**Hidden** of the layout, or of the preset chosen) and, in a grid with
  cells, those in a cell;
- **Chosen breakpoints** - the views of the breakpoints you tick in **Breakpoints**; **Run
  checks** is off until at least one is ticked.

The views are taken once, when the run starts. The panel remembers the last choice; no setting
holds it. A finished run names the views it checked ("Checked: mobile, tablet"), so a view left
out never reads as passed; a chosen breakpoint no view shows is not run and a notice names it
("Not run: no view shows w1600."). The same choice is at [visual regression](visual-regression),
the [Flows panel](playwright-flows#flows-panel) and the [Lighthouse panel](#lighthouse).

A single plugin's own check (its command, such as the SEO or responsive images check) run over
the same views adds to the last run: only that plugin's findings, failures and skipped views are
replaced, every other plugin's findings stay in the list, and the progress details show that
plugin's new rows. **Export** writes the run as the panel shows it.

**Run one check or a selection again.** Once a run has finished, the panel runs single checks
again without a full run:

- **Run *check* again** in an unfolded row of the progress details, and beside the plugin filter
  for the plugin chosen there.
- In the unfolded details, a checkbox per check and **Run selected again** for the ticked ones.

The run goes over the last run's views and page - the views of the run shown, not the current
**Run in** choice. Each check's result is merged into the last run:
its findings and its rows of the progress details are replaced, every other check's findings and
rows stay. A run of every check, over other views or of another page replaces the last run.
The controls are there only after a run and not while one is in progress. An AI agent does the same with
`checks_run` and `plugins` over the same views; its answer and the run's file under
`.rbrowser/out/checks/` hold that selection's run alone. A plugin or view filter whose
choice is no longer in the run falls back to *All*.

**Help** opens the rule's page where **Open links in** says (`ui.openLinksIn`, Settings ›
General › Appearance): your default browser (the default), the active view, or a question each
time. Only `http` and `https` links open, at most three within five seconds; a link that is
refused says why in the status bar.

### While the checks run

> **Built for 0.8, not accepted on Windows yet.**

The panel shows the run as it goes: a progress bar with "3 of 12 checks" - one check is one
plugin in one view - the seconds so far and, once a previous run measured how long each plugin
takes, an estimate ("about 40 s left"). Below it **one row per plugin**, so eleven plugins in nine
views are eleven rows that read at a glance: its state as an icon and a word (**Running**,
**Waiting**, **Done**, **Failed**, **Skipped**), its id, how many views are through ("7/9 views"),
its findings ("21 findings", a muted "Nothing found") and a badge only for the views that run,
failed or were skipped ("Running: laptop, w1600", "Skipped: mobile"; more than three views as a
number, "Skipped: 6 views"). Running plugins are on top, then the waiting ones, then the finished
ones. A finished plugin without findings stays muted, a failed one is red with a crossed circle,
a skipped one muted with a slashed circle - never colour alone. **Unfold a row** for its views,
each with its state and findings or the reason in a sentence. A plugin's findings appear as soon
as it is done, not only at the end.

**After the run** the rows fold into **one summary line**: "90 checks in 61 s", with "1 failed" or
"9 skipped" where there are any, and **Details** to unfold the same rows again. A cancelled run
says so: "Cancelled: 47 of 99 checks in 30 s".

**Skipped for the engine.** A check plugin that needs Chromium does not fail in a Firefox or WebKit
view; it is **skipped** there with the reason "This check needs a Chromium view; this view is
WebKit." - no red line, no failure. Accessibility (axe), Fonts, Outline, PWA check, Lighthouse and
Coverage are skipped in Firefox and WebKit views, also when you name such a view alone (they used
to answer "Nothing found"); SEO, Console, Error report and Visual regression are not skipped. A skipped view is
not a clean one: its findings are unknown, so the run's `findings.json` lists it under `skipped`
(plugin, view, `reason: "engine"`, the engine).

**Cancel** in the panel, `⌘ K Q` or the command palette stops the run: checks not started are
skipped, running ones are dropped, and the findings of the checks that finished stay. The status
bar says when a run starts, when it is done (with its duration and the number of findings) and
when it was cancelled. A plugin that fails says so in a sentence with the view and the reason
("The check plugin a11y-axe failed in mobile: … Its findings are missing." - a reason without
a closing period gets one), and the same goes to the log.

An AI agent runs the same with the MCP tool `checks_run` and gets the findings as the answer.
Its `target` is `"all"` (the default), `"visible"`, a view id, a breakpoint id, or a list of view
ids and breakpoint ids; an empty list or an unknown id is an error with the reason. The answer
names the views checked (`views`) and the chosen breakpoints no view shows (`notShown`), and
holds each plugin × view job (done with its count, failed with its code and the parameters of its
sentence, skipped with the reason), the skipped views and whether the run was cancelled;
`checks_cancel` cancels the run in progress.

**A page by its address.** With `url` the run checks that page instead of the views' own: SEO,
[Security headers](security-headers), Lighthouse and [HTML validation](#html-validation)
follow it. Every other check reads only the page its view shows - a check plugin of your own or a
third party's too, unless its manifest declares that it follows `url`
([Plugin development](plugin-development#the-manifest)): for a view that shows another
page (compared without fragment, sign-in, default port and a trailing `/`) it is **skipped** with
`reason: "url"` ("This check reads only the page its view shows, not ...").
An address with a user name or password (`https://user:pw@host/`) is refused before anything
runs: set the environment's [Basic auth](sessions-and-environments#basic-auth) credentials
(`⌘ E A`) instead. A view that shows such an address is checked without them, so no finding, run
file, export or answer names the password. A check that cannot
read the page asked for is skipped the same way with its own reason (in the answer and in
`findings.json`) - never done with the findings of the view's page. There is no tool for the progress of a running check; the panel shows it.

The [page's context menu](grid-and-views#the-pages-context-menu) has a **Checks ›** entry:
**Run all checks** for every view, then one entry per check plugin - SEO, Lighthouse,
Accessibility (axe), PWA check, Coverage, Error report, HTML validation, Structured data - for
the view you right-clicked. A plugin that is off or not trusted is not listed.

## Findings

A finding names its plugin and rule (`visual-regression.differs`), a severity, a message, the page
URL, the views, and where it applies the element's selector. Its **id is stable**: the same
problem on the same page gets the same id in the next run, so you can follow it over time.

Each run is saved as `.rbrowser/out/checks/<run-id>/findings.json` (the format is
`schema/findings.v1.json` in the repository), with the plugin × view pairs it did not check under
`skipped` ([above](#while-the-checks-run)); the last **Runs kept** (`checks.keepRuns`, 10) stay.

## Export the findings

The findings panel's **Export** button writes the last check run as a file; its arrow picks the
format. `⌘ K B` (`checks.export`) does the same from the keyboard, and the status bar names the
file written.

| Format | What it holds |
| --- | --- |
| SARIF 2.1.0 | One run per check plugin, each result with its breakpoints, views, engines and URL - for code-scanning viewers such as VS Code's SARIF Viewer |
| JUnit XML | One test suite per breakpoint, one test case per rule - for CI test reports |
| HTML | One file that opens offline, without a request anywhere |
| JSON | `findings.json` as the run wrote it |

The file goes to `.rbrowser/out/exports/<run-id>.<extension>` in the project, or to the folder
you set. Settings › Checks › Findings:

- **Export format** (`checks.export.defaultFormat`, SARIF) - the button's, the command's and
  `rbrowser check`'s without `--format`.
- **Fail on** (`checks.export.failOn`, errors) - from which severity `rbrowser check` exits
  with 1.
- **Export folder** (`checks.export.dir`, empty) - a relative folder lies below `.rbrowser/out/`;
  an absolute one only in your user settings. Agents cannot change it.

### `rbrowser check`

```text
rbrowser check [--plugins <id,...>] [--format sarif|junit|html|json] [--out <path>] [--fail-on error|warning|info]
```

Runs the checks in the project's running rBrowser, writes the export and exits **0** without a
finding at or above the threshold, **1** with one, and **2** when a plugin failed, the run was
cancelled, no rBrowser runs for the project (the message says how to start one) or the command
line is wrong. `--out` is any file you name.

Over MCP, `checks_export { format, path }` writes the last run below `.rbrowser/out/` or the
export folder and answers the path.

## Tune the rules

Under **Settings › Checks › Findings** (project, local or user):

```json
"checks": {
  "rules": { "visual-regression.differs": "warning", "visual-regression.no-baseline": "off" },
  "ignore": [ { "rule": "visual-regression.*", "url": "*/admin/*" } ]
}
```

| Setting | What it does |
| --- | --- |
| **Rule overrides** (`checks.rules`) | Per rule id (`plugin.rule`): `off`, or the severity its findings get |
| **Ignored findings** (`checks.ignore`) | Findings to leave out; an entry names a `rule`, a page `url` and an element `selector` (globs, `*` for any text) - every field it names must match |
| **Checks at once** (`checks.parallel`) | How many check plugins run at once per view (4) |
| **Runs kept** (`checks.keepRuns`) | How many runs stay on disk (10) |

A project can switch rules off for the whole team; the Findings panel says how many findings the
project turned off, and which - a line that folds open to list them - so nothing disappears
unnoticed.

## The check plugins

`⌘ K K` runs every check plugin below in every view; each also has a command of its own. `⌘` is
the leader `Ctrl+Shift+Space`. Most of them need Chromium views; in a Firefox or WebKit view they
are [skipped for the engine](#while-the-checks-run).

| Plugin | Own command | What it finds | More |
| --- | --- | --- | --- |
| Accessibility (`a11y-axe`) | `⌘ K A` | axe-core's rules, WCAG 2.2 AA by default | [below](#accessibility-axe) |
| SEO (`seo`) | `⌘ K S`, `⌘ K H`, `⌘ K P` | Meta, indexability, canonical, alt texts, hreflang, parity of the views | [SEO check](seo) |
| Lighthouse (`lighthouse`) | `⌘ K L` | Lighthouse's failed audits per breakpoint | [below](#lighthouse) |
| Outline (`outline`) | `⌘ K O` | Skipped headings, several `h1`, no `main`, missing alt and labels, broken links | [Outline](devtools-panels#outline) |
| Console (`console`) | - | Uncaught exceptions and `console.error` calls | [Console](devtools-panels#console) |
| Fonts (`fonts`) | `⌘ K F` | Fonts from third-party hosts, missing `font-display`, no WOFF2, missing preloads, small text, tight lines, fallback fonts, headings that do not scale | [Fonts](fonts) |
| Overlays (`overlays`) | - | Small targets, small text, text clipped under WCAG text spacing, unneeded scrollbars, positive `tabindex` and unseen focusable elements of the tab order - while those overlays are on | [Overlays](overlays) |
| Coverage (`coverage`) | `⌘ K C` | CSS and JS files mostly unused in every view, CSS rules only some breakpoints use, functions no view ran | [below](#coverage) |
| PWA check (`pwa-check`) | `⌘ K M` | Web app manifest, icons, start URL, service worker, offline cache, Chromium's installability errors | [below](#pwa-check) |
| Error report (`error-report`) | `⌘ K E` | JS exceptions, 404/410 and 5xx, mixed content, CSP violations, deprecations - per view | [below](#error-report) |
| HTML validation (`html-validate`) | `⌘ K V` | Markup errors in the page source, like the W3C validator: duplicate ids, elements where they are not allowed, missing required attributes, obsolete elements | [below](#html-validation) |
| Structured data (`structured-data`) | `⌘ K T` | schema.org data (JSON-LD, Microdata, RDFa) the vocabulary does not know, values of the wrong kind, what a rich result needs | [Structured data](structured-data) |
| Responsive images (`responsive-images`) | `⌘ K N` | Image files too large or too small for the view's pixel density, `srcset` without `sizes`, an LCP image loaded lazily or without high priority | [Responsive images](responsive-images) |
| Security headers (`security-headers`) | `⌘ K U` | Missing or weak CSP, HSTS, frame protection, `nosniff`, `Referrer-Policy`, `Permissions-Policy`, CORS with credentials, cookie flags - one finding per URL and environment | [Security headers](security-headers) |
| Consent check (`consent-check`) | `⌘ K Y` | Requests to other sites and cookies that are not essential before consent; `⌘ K K` reads the view as it is | [Consent check](consent-check) |
| Width sweep (`width-sweep`) | `⌘ B W` | Layout breaks between the breakpoints; `⌘ K K` does not sweep, only `⌘ B W` does | [below](#width-sweep) |
| Visual regression | `⌘ C R` | Views that differ from their baselines | [Visual regression](visual-regression) |

When two plugins find the same problem at the same element - a missing alt text found by the SEO
check, the accessibility check and the outline - the Findings panel shows **one** finding. Two
kinds of problem have one source plugin: an uncaught exception is the error report's while it is
active (the console check leaves it out), and schema.org data without a type or with an unknown
one, a property a rich result needs and JSON-LD that is no valid JSON are the structured data
check's while it is active (the SEO check leaves them out). With the source plugin switched off
or not installed, the other one reports them.

Besides the plugins, rBrowser reports one rule itself while you browse:
`media.unsupported-format`, an Info finding for a video or audio the views cannot play - see
[Media formats](media-formats).

## Accessibility (axe)

`⌘ K A` (or `⌘ K K`) runs [axe-core](https://github.com/dequelabs/axe-core) 4.14.1, bundled with
rBrowser, in every view at once. Each violation becomes a finding per rule and element that names
the breakpoints it occurs in ("only in mobile"); its severity follows axe's impact (critical and
serious are errors, moderate a warning, minor information). axe runs in an isolated world for the
duration of the run only: the page never sees it, and the page's Content Security Policy does not
stop it.

**Settings** under **Checks › Accessibility** ([reference](settings#accessibility)):

| Setting | What it does |
| --- | --- |
| **Rule tags** (`a11y-axe.tags`) | The axe tags whose rules run (`wcag22aa`; a WCAG level includes the lower ones; also `best-practice`, `section508`, `EN-301-549`, `experimental`) |
| **Rules on and off** (`a11y-axe.rules`) | Single rules by id, such as `"color-contrast": false` |
| **Included / Excluded selectors** (`a11y-axe.include`, `.exclude`) | Check only parts of the page, or leave parts out (ads, widgets) |
| **Report results that need review** (`a11y-axe.reportIncomplete`) | Also report what axe could not decide alone, as information |

The project key `checks.axe` in the same section is not read by the plugin; use `a11y-axe.tags`.

**MCP:** `a11y_check` (optional `tags` for one call) answers the findings with the views and
breakpoints of each.

## Lighthouse

`⌘ K L` runs [Lighthouse](https://developer.chrome.com/docs/lighthouse) 13.7.0 once **per Chromium
breakpoint**, each with that breakpoint's size, pixel ratio, mobile setting and user agent, one
after another. Lighthouse runs in a headless browser of its own, so your views do not navigate.
Failed audits (a score below 0.9) become findings per breakpoint; audits that name elements give
one finding per element.

`⌘ K 4` (`plugin.lighthouse.run_visible`, **Run Lighthouse in the visible views**) measures only
the Chromium breakpoints the grid shows when the run starts.

The **Lighthouse** panel (`⌘ X P`) shows a card per breakpoint with a score tile per category (0
to 100, coloured by its rating) and the change since the last run as an arrow; **Run** and
**Cancel** are in its header, and **Run in** beside them - **All views**, **Visible views** or
**Chosen breakpoints**, as [in the Findings panel](#run-the-checks). The panel keeps the choice of
its last run, and a run names the breakpoints it measured ("Measured: mobile, desktop"). **Open the page** opens the measured page (only an `http` or
`https` address) where **Open links in** (`ui.openLinksIn`) says - your browser by default. The HTML and JSON reports
are saved in `.rbrowser/out/lighthouse/<run>/<breakpoint>.html` and `.json`; the panel opens
them ([below](#opening-a-report)), lists every run ([History](#history)) and compares two
([Comparing two runs](#comparing-two-runs)). In a `⌘ K K` run Lighthouse measures each Chromium
view and saves each view's measurement as a run of its own (`<run>-v<view>`), listed in the
history beside the others; its findings go to the checks run. The scores of the newest run of a
page also stand under every view that shows it, in the
[Lighthouse bar](grid-and-views#the-lighthouse-bar). A breakpoint without its own pixel
ratio is measured at 1. A page Lighthouse cannot load is a failure of the check with its reason
(the network error or HTTP status), and a page behind a sign-in says so - see
[Basic auth](sessions-and-environments#checks-that-fetch-the-page-themselves).

**Needs:** the Node runtime (**Settings › Engines › Node runtime**) and a Chromium-based browser
for Lighthouse to run in. rBrowser looks for Playwright's Chromium, then an installed Google
Chrome, then Microsoft Edge, in your user profile and in the machine-wide program folders.
**Lighthouse browser** (`engines.lighthouseBrowserPath`, Settings › Engines › Node runtime) names
one instead: the full path of an existing program, or empty to search. A browser set there is used
as it is; if it is missing, the run says so rather than taking another. The diagnostics log shows
`lighthouse: browser <path>` or `lighthouse: no browser found; looked at: …`.

On macOS rBrowser looks for Playwright's Chrome for Testing, then Google Chrome, Microsoft Edge
and Chromium in `/Applications` and `~/Applications`. **Lighthouse browser** also takes an app
(`/Applications/Google Chrome.app`).

A failed check names its command and says in a sentence what went wrong, in the status bar, the
log and MCP answers alike.

**No processes left behind.** Each run closes its browser when it ends - finished, failed or
cancelled - kills the whole process tree of a browser that does not close, and removes its own
profile folder. When the Node sidecar stops, it cancels every run first. On Windows the sidecar
runs in a job object of its own, so everything it started ends with it - on stop, crash, restart
or when rBrowser quits. The diagnostics log names each browser
(`lighthouse: browser started pid=…`, `lighthouse: browser ended pid=… (closed)` or `(killed,
processes=…)`) and the tree's end (`the sidecar's process tree ended`, with `left`).

**Settings:** the categories in the project, **Checks › Lighthouse** (`checks.lighthouse`:
`performance`, `accessibility`, `best-practices`, `seo`; empty for all four), and **Throttling**
(`lighthouse.throttling`: simulated by default, applied in the browser, or none), **Report
window** (`lighthouse.reportWindow`, [below](#opening-a-report)) and **Runs kept**
(`lighthouse.keepRuns`, [History](#history)) ([reference](settings#lighthouse)).

**MCP:** `lighthouse_run` (optional `breakpoints`, or `target`: `"visible"`, a view id, a
breakpoint id or a list of view ids and breakpoint ids; `categories`, `url`) answers the scores
and the report paths; a `url` must be on a site the views show unless **Lighthouse on any address**
(`plugins.lighthouseAnyUrl`) is on ([Plugins](plugins#what-a-plugin-may-do));
`lighthouse_status` the run going on and the last scores; `lighthouse_cancel` stops it.
`lighthouse_reports` works with the saved runs:

- `{"action": "list"}` - every run with its start time, breakpoints, scores and report paths;
- `{"action": "open", "run": "YYYYMMDD-HHMMSS", "breakpoint": "mobile"}` - shows a report in the
  report window (both optional: the newest run, the target or active view's breakpoint); the
  answer's `window.opened` says whether it opened, `window.reason` why not;
- `{"action": "compare", "breakpoint": "mobile", "runs": ["...", "..."]}` - the scores and
  metrics of two runs with their change.

An agent cannot delete runs, cannot change **Runs kept** and cannot open anything outside
`.rbrowser/out/lighthouse/` (see [MCP tools](mcp-tools)).

**Limits today:**

- The package does not contain Lighthouse itself yet, so a run there fails; it works in a
  development build.
- Lighthouse's browser has its own profile: a page behind a login is measured logged out.
- Firefox and WebKit breakpoints are skipped with the reason.

### Opening a report

Every Lighthouse run saves an HTML report per breakpoint in
`.rbrowser/out/lighthouse/<run>/<breakpoint>.html`. To read one inside rBrowser:

- in the Lighthouse panel, under **Reports in the project**, click **Open report** next to a
  breakpoint, or click a breakpoint of any run in the [History](#history);
- or press `⌘ K R` (Open the Lighthouse report): the newest run's report of the active view's
  breakpoint.

The report opens in a **report window** of its own. **Report window**
(`lighthouse.reportWindow`, Settings › Checks › Lighthouse) decides how many:

- **One report window** (`single`, default): each report you open replaces the one shown.
- **A window per report** (`perReport`): every report gets its own window, so you can put two
  runs side by side. At most 8 report windows are open; beyond that the oldest shows the new
  report.

**What a report can do.** A Lighthouse report is a web page with scripts. rBrowser keeps it
apart:

- It runs in its own window, never in the toolbar, a panel or a view of the grid.
- It cannot talk to rBrowser, to plugins or to the network; it loads nothing from outside.
- rBrowser opens only reports below `.rbrowser/out/lighthouse/` of the open project, and only
  while the workspace is trusted - a report stops loading when the project's trust is revoked. A
  path with `..`, an absolute path or a link (symlink or junction) leading elsewhere is refused.
- A link in the report ("Learn more") opens where **Open links in** (`ui.openLinksIn`) says -
  your browser or the active view; `http` and `https` only. Other navigation and popups are
  blocked.

### History

The **History** section of the Lighthouse panel lists every run on disk, newest first: its start
time (UTC), whether it is the latest or was cancelled, and its breakpoints with their
Performance score. Click a breakpoint to open its report.

To delete a run, click the bin icon beside it and confirm with **Delete** (or **Keep**); the run
folder and all its reports are removed. `⌘ K D` (Delete a Lighthouse run) opens the panel at the
history. Deleting works only in a trusted workspace.

**Runs kept** (`lighthouse.keepRuns`, Settings › Checks › Lighthouse, default `0`) keeps every
run. Set a number, and after each run the oldest runs beyond it are deleted. Only you can set it;
an AI agent cannot change it over MCP.

### Comparing two runs

Under **Compare two runs**, pick a breakpoint and two of its runs (the two newest are preset) and
click **Compare**. The table shows, for the older (**Before**) and the newer run (**After**):

- the category scores (Performance, Accessibility, Best Practices, SEO) and their change;
- the metrics First Contentful Paint, Largest Contentful Paint, Total Blocking Time, Cumulative
  Layout Shift and Speed Index, with their change (green when better, red when worse).

To see both full reports side by side, set **Report window** to **A window per report** and open
both.

## Coverage

> **Built for 0.8, not accepted on Windows yet.** Chromium views only; Firefox and WebKit views
> are named once as not measured, and a check run skips them for the engine.

Which CSS and JavaScript does each breakpoint really use? Coverage measures **every Chromium view
at once** - CSS rule usage and V8's precise coverage - and compares them: a file most of which no
view uses, a CSS rule only the desktop breakpoints use, a function no view ran.

| Keys | Command | What it does |
| --- | --- | --- |
| `⌘ K C` | `plugin.coverage.run_load` | **Page load**: reloads every view, waits for a quiet network, measures, shows the panel |
| `⌘ K I` | `plugin.coverage.start` | **Interaction**: starts measuring in every view - click and scroll (synced) |
| `⌘ K X` | `plugin.coverage.stop` | Ends the interaction measurement and reports |
| `⌘ K J` | `plugin.coverage.export` | Writes the last measurement to `.rbrowser/out/coverage/coverage.json` and `coverage.csv` |

The **Coverage** panel (in the plugin panels, `⌘ X P`) shows **one row per file** with one value:
the bytes and share no breakpoint uses - the least of any breakpoint that loads it - with a bar,
the largest first, so the biggest saving leads (sizes counted as DevTools counts them). When the
breakpoints differ, a badge gives the span ("9-28 %"); **Show the values per breakpoint** unfolds
the row with each breakpoint's value. The type stands as a badge before the name - **CSS** or
**JS** by content, so a style sheet a dev server such as Vite delivers as a script module is CSS -
and the name is one line, shortened, with the full address in its tooltip. Tabs filter **All**,
**CSS** and **JS** (with their counts), a field filters by address, and a **Total** row sums the
unused bytes. A view that cannot be measured (Firefox, WebKit) is named once above the table
("Not measured: mobile (Firefox)."), not in every row. **Rules and source** opens a file's detail
as a card: its CSS rules with the breakpoints using each, its source in colour with the unused
parts marked and, for scripts, its functions. Tracking never stays on after a run.

**Findings** (rule group `coverage`): `unused-file` - a file of at least **Smallest file
reported** with more than **Unused share reported** unused in every view (warning);
`rule-partial` - a rule only some breakpoints use, naming them (information); `function-unused`
- a function no view ran (interaction runs only).

**Settings** under **Checks › Coverage** ([reference](settings#coverage)): **Smallest
file reported** (`coverage.minBytes`, 10,240 bytes), **Unused share reported** (`coverage.unusedPercent`,
50 %), **Default mode** (`coverage.defaultMode`, `load` or `interaction`), **Third-party files**
(`coverage.thirdParty`, on), **Ignored files** (`coverage.ignore`, URL patterns such as
`*/vendor/*`), **Network idle time** (`coverage.idleMs`, 500 ms) and **Load timeout**
(`coverage.loadTimeoutSeconds`, 30 s).

**MCP:** `coverage_get` (`mode`: `load` measures again, `delta` reads the running interaction,
`last` the last result) answers per view and file the total, used and unused size;
`coverage_start` and `coverage_stop` run an interaction measurement; `coverage_file` reads one
file's detail. The export has no tool - `coverage_get` answers the data.

## PWA check

> **Built for 0.8, not accepted on Windows yet.** Chromium views only. The offline test asks the
> service worker's caches; a test with the view really offline, and jumping from a finding into
> the panel, are *planned*.

Is the page an installable web app? `⌘ K M` checks the page of every view: the web app manifest it
links, its icons, the start URL, the service worker and Chromium's own installability verdict.
Each URL is fetched once - only from the page's own origin, at most four requests a second - and
its findings appear in every view that shows it. Behind
[Basic auth](sessions-and-environments#checks-that-fetch-the-page-themselves) those requests
are signed in with the environment's stored credentials; without them the check says the page
asks for a sign-in.

| Keys | Command | What it does |
| --- | --- | --- |
| `⌘ K M` | `plugin.pwa_check.check` | Checks every view's page; the findings go to the Findings panel |
| `⌘ P W` | `plugin.pwa_check.panel` | Shows the **PWA** panel |

The **PWA** panel has tabs: **Findings** (with their number), **Manifest**, **Icons**, **Service
worker** and **Installability**; in a narrow panel the tabs scroll. The findings are a table with
the severity as a badge; click a finding's message and its tab opens with the focus on the spot
(the icon, say). The manifest and the service worker are tables, every icon is a card with a
preview (the maskable safe zone drawn in as a circle over a checkerboard), the page is a choice,
and views not checked or a shortened answer are one note. **Check again** is the main action;
**Send to the findings panel** sends the findings there. The
last report is saved as `.rbrowser/out/pwa-check/report.json`.

**Rules** (group `pwa-check`): the manifest is linked, loads, has a JSON content type and is
valid, with a name, `start_url`, an app `display` and 192 and 512 px icons, plus the recommended
members (`manifest.*`); each icon loads, is an image and matches its declared size and type
(`icons.*`); the start URL lies in the `scope` and answers 200 (`start_url.*`); the service worker
runs in a secure context, is registered, active, controls the page and has a fetch handler
(`sw.*`); the caches hold the start URL (`offline.not_cached`); each of Chromium's installability
errors (`install.error`); `theme-color` and `apple-touch-icon` (`meta.*`). A manifest or icon on
another origin is named, not fetched (`fetch.other_origin`). Turn single rules off or change their
severity with **Rule overrides** (`checks.rules`, such as `"pwa-check.meta.apple_touch_icon": "off"`).

**Settings** under **Checks › PWA** ([reference](settings#pwa)): **Offline test**
(`pwa-check.offline.enabled`, on) and **Time limit of one check** (`pwa-check.timeoutMs`, 30 s).

**MCP:** `pwa_check` (`target`) answers the findings; `pwa_icon` one icon as a `data:` URI with
its real size and format.

## Error report

> **Built for 0.8, not accepted on Windows yet.** Chromium views only.

One report of everything that went wrong in every view: **JS exceptions**, **404/410** and
**5xx** responses, **mixed content** (blocked or passive), **CSP violations** and
**deprecations**. The same error in four views is **one entry with four view dots**; an error not
every view had says so - "only in views: mobile", such as an image only the mobile `srcset` asks
for. Numbers, ids, cache busters and stack positions are ignored when entries are matched.

| Keys | Command | What it does |
| --- | --- | --- |
| `⌘ K E` | `plugin.error_report.run` | **Report now**: writes the report, sends the findings to the Findings panel, shows the panel |
| `⌘ K Z` | `plugin.error_report.clear` | Clears the report |
| `⌘ P E` | `plugin.error_report.panel` | Shows the **Error Report** panel |

The panel has **Report now** (the main action) and **Clear** in its header. It lists the entries by
category with a count badge each; an entry shows its severity as a word, a dot per view, "only
in: …" as a badge, and below it its detail: the source with a tooltip, the request, and the stack
trace in [syntax colours](devtools-panels#syntax-colours). **Report now** writes `report.json` and `report.html` to
`.rbrowser/out/error-report/`. With **Reload before the report** it reloads every view first and
waits until its network is quiet (up to 10 s per view).

**Findings** (rule group `error-report`): errors for `js-exception`, `http-server-error`,
`http-not-found` and `mixed-content-blocked`; warnings for `csp-violation` and
`mixed-content-passive`; information for `deprecation`.

**Settings** under **Checks › Error Report** ([reference](settings#error-report)):
**Categories and severities** (`error-report.rules`), **Ignore patterns** (`error-report.ignore`,
globs matched against an error's URL, source and text), **Reload before the report**
(`error-report.reloadBeforeReport`, off), **Include third-party origins**
(`error-report.thirdParty`, on) and **Since the page loaded** (`error-report.sinceNavigation`, on).

**MCP:** `errorreport_get` (`reload`, `limit`) answers the report; with `reload: true` it reloads
the views, and the next call answers the fresh load. `errorreport_clear` clears it.

## HTML validation

Is the page's markup valid HTML? `⌘ K V` (or `⌘ K K`) validates one of two **sources**
(**Source**, `html-validate.source`):

- **Source as served** (`raw`, the default): the bytes the server sent, as the W3C validator
  checks them; findings name a line and column. The source comes from the view itself, with its
  cookies and session; no second request is made.
- **Rendered DOM** (`rendered`): the page as it is now - what scripts built and what the browser
  made of the markup; findings name the element by its selector, since the lines of a serialized
  DOM mean nothing.

A source of more than 1 MiB is not validated, and the check says so. Views showing the same
source are validated once, and each finding names the views and breakpoints it was found in.

**When a view has no source as served.** The source as served is what the view still holds of
the page. If the browser no longer holds it, the check takes the page's body from the view's own
network log when that log has it - only for a page that loaded with a `2xx` status, and never by
sending a second request. Otherwise the check's failure in the Findings panel says why, ending
with "Its findings are missing.":

| The view | The check says | What helps |
| --- | --- | --- |
| Shows a sign-in instead of the page (HTTP 401 or 407) | The server asks for a sign-in, so there is no source to validate | Store the environment's [Basic auth](sessions-and-environments#basic-auth) credentials (`⌘ E A`), let the view reload, run the check again. The sign-in page's body is never validated in the page's place. |
| Has not finished loading | The page is not loaded yet | Wait until it has, then run the check again |
| No longer holds the page as the server sent it | The view no longer holds the page | Reload the view and run the check again. If the server forbids keeping the page (`Cache-Control: no-store`), first switch on **Collect network requests from the start** (`mcp.collectNetwork`, **Settings › Automation › MCP**) or set **Source** to **Rendered DOM** |
| Anything else | No source as served, with the browser's own words as the detail | - |

**A page asked for by address.** When an AI agent's `checks_run` names another page in `url`
than the views show ([above](#while-the-checks-run)), HTML validation fetches that page itself -
its source as served, redirects followed, signed in with the environment's
[Basic auth](sessions-and-environments#checks-that-fetch-the-page-themselves) - and
validates it as the source as served, whatever **Source** says; each finding names that address.
When the page cannot be read - the address is refused, the server still asks for a sign-in,
answers an error status or no HTML, or the source is larger than 1 MiB - the check is skipped
with that reason; it never validates the view's own page in its place.

| Keys | Command | What it does |
| --- | --- | --- |
| `⌘ K V` | `plugin.html_validate.validate` | Validates every view's page source; the findings go to the Findings panel |

**Two validators** (**Validator**, `html-validate.engine`):

- **html-validate (offline)** (`builtin`, the default): [html-validate](https://html-validate.org)
  (MIT), bundled with rBrowser, runs on this device with a rule set close to HTML conformance -
  no style rules. Nothing leaves the device.
- **Nu HTML Checker** (`nu`): the W3C validator's own engine (`vnu`) at the address you set in
  **Nu HTML Checker address** (`html-validate.nuAddress`, `http` or `https` only), for example a
  local `vnu` in a container at `http://localhost:8888/`. This is a **user setting only** - a
  project cannot set it - and it is empty by default. Only when you set it does the page source
  leave rBrowser: to a local `vnu` it stays on your machine; with `https://validator.w3.org/nu/`
  the source of every validated page goes to the W3C. The request is sent from the page's own
  context, so the page's Content-Security-Policy (`connect-src`), mixed content (an `http`
  checker from an `https` page), local network access rules, or a checker that allows no
  cross-origin requests can refuse it; the check then says that the page did not let the request
  through, with the reason, and points to the built-in engine (`nu_blocked`). Any other failure
  of the checker is an error of the check with its address and reason, never a silent switch to
  the built-in engine. Choosing the Nu HTML Checker without an address is an error too.

**Findings** carry the rule, the message, the line and column in the source and an excerpt, as
an error or a warning. html-validate's rules go by their own ids (`no-dup-id`,
`element-permitted-content`, `element-required-attributes`, `deprecated`, …); the Nu HTML
Checker's messages are `nu-error`, `nu-warning` and `nu-info`. A finding with a line also names
the element at that place, so **click** it in the Findings panel and the element is highlighted in
the view, as a rendered finding always is.

**Project rules.** A project can set the levels and options of the rules in
`.rbrowser/htmlvalidate.json`, read only in a [trusted workspace](workspace-trust); it
takes precedence over **Rules off**:

```json
{
  "rules": {
    "no-unknown-attributes": "warn",
    "no-raw-characters": "off",
    "no-dup-id": "error"
  }
}
```

A level is `off`, `warn`, `error` (or 0 to 2), or a pair of a level and a small object of
options (`["error", { ... }]`). Only `rules` is read:
a file with `plugins`, `extends`, `elements`, `transform` or anything else that could load code
is refused, as is a rule html-validate does not ship here or a `nu-*` rule; the file holds at
most 128 rules in 64 KiB. `no-unknown-attributes` is off unless the file switches it on. An
invalid file is an error of the check with the reason; in an untrusted workspace it is not read.

**Settings** under **Checks › HTML validation** ([reference](settings#html-validation)):

| Setting | Default | What it does |
| --- | --- | --- |
| **Validator** (`html-validate.engine`) | `builtin` | `builtin` (html-validate, offline) or `nu` (the Nu HTML Checker) |
| **Nu HTML Checker address** (`html-validate.nuAddress`) | empty | The checker's address; user settings only; protected, so MCP cannot set it |
| **Rules off** (`html-validate.disabledRules`) | none | Rules left out by id - such as `no-raw-characters`, or `nu-info` for the Nu checker's information messages |
| **Lowest severity** (`html-validate.minSeverity`) | `warning` | `error` reports errors only, `warning` errors and warnings, `info` also the Nu checker's information messages |
| **Source** (`html-validate.source`) | **Source as served** | **Source as served** (`raw`) or **Rendered DOM** (`rendered`) |

**MCP:** `html_validate` (`target`, and `engine` and `source` to choose the validator and the
source for one call) answers the findings with rule and line and column or selector, each with
the views and breakpoints it was found in, the `source` validated and `projectRules` - `applied`,
`none` or `untrusted`.

## Width sweep

The views show fixed breakpoints, so a layout that breaks only between two of them - at 731 px,
say - is easy to miss. The width sweep drives **one view** through a range of widths, by default
320 to 1920 px in steps of 10 px, then looks at every pixel around each change, and reports the
widths where the layout breaks as **ranges** in the Findings panel:

- **Horizontal overflow** - the page wider than the view, with the element that causes it; a
  `100vw` box beside a classic scrollbar is not reported;
- **Text cut off** - text wider than its box under `overflow: hidden` or `text-overflow`;
- **Overlapping elements** - visible neighbouring elements on top of each other.

A finding reads *700-740 px: horizontal overflow caused by `.hero img`*; it highlights the
element like any finding. **Show at 720 px**, the button beside it, sets the finding's view to the
middle of the range and highlights the element: the view leaves sync and keeps that width until
**Escape** in the view, **Cancel**, another width or **Show a finding's width for**
(`width-sweep.showSeconds`, 120 s) ends it; then it gets its own width and sync back.

While the sweep runs, the [activity bar](toolbar#activity-bar) shows how far it is - "Width
sweep: 40 of 160" - with **Cancel**.

While it runs, the swept view leaves [sync](sync) and the other views keep their page and
size. When it ends - finished, cancelled, or **Escape** pressed in the view - the view gets its
own width and its sync back.

| Keys | Command | What it does |
| --- | --- | --- |
| `⌘ B W` | `plugin.width_sweep.run` | Sweeps the active view (from the page's context menu, **Checks ›**: the view you right-clicked) |
| `⌘ B Q` | `plugin.width_sweep.cancel` | Cancels the sweep that is running, or ends a shown width |
| `⌘ B V` | `plugin.width_sweep.show` | Shows the view at a finding's width - from a finding's **Show at N px**; pressed alone it says that a finding names the width |

A check run of every plugin (`⌘ K K`) does not sweep: it would resize every view. The rules'
levels are set in [Tune the rules](#tune-the-rules) like any check's. Chromium views only.

**Settings** under **Checks › Width sweep** ([reference](settings#width-sweep)):

| Setting | Default | What it does |
| --- | --- | --- |
| **First width** (`width-sweep.from`) | 320 | The first width a sweep sets, in CSS px (120 to 3840) |
| **Last width** (`width-sweep.to`) | 1920 | The last width, in CSS px |
| **Step** (`width-sweep.step`) | 10 | How far apart the widths of the first pass are; around every change the sweep looks at each pixel |
| **Look for** (`width-sweep.kinds`) | all three | Horizontal overflow, Text cut off, Overlapping elements |
| **Show a finding's width for** (`width-sweep.showSeconds`) | 120 | How long **Show at N px** holds the view at the width, in seconds (10 to 240) |

**MCP:** `sweep_run` (`target`, and `from`, `to`, `step`, `kinds` for one run) sweeps a view and
answers the ranges found; `sweep_show` (`target`, `width`) shows a view at a width;
`sweep_cancel` ends the sweep or the shown width.

## Write a check

A check is a plugin of the kind `check-plugin`: it gets the page of each view and returns findings
in the shared format. See [Plugin development](plugin-development) and the SDK template
`sdk/templates/check`.
