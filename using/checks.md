# Checks and findings

Every check in rBrowser - visual regression, accessibility, SEO, Lighthouse and more - reports into
**one list of findings**: what is wrong, how bad, on which page, in which breakpoints, and which
element. One run checks every view at once.

## Run the checks

| Keys | Command | What it does |
| --- | --- | --- |
| `⌘ K K` | `checks.run_all` | Run every check plugin in every view |
| `⌘ K Q` | `checks.cancel` | Cancel the check run in progress |
| `⌘ P F` | `panels.findings` | Show the Findings panel |

The **Findings panel** is the first entry of the [plugin panels](devtools-panels#where-the-panels-open),
floating or docked with them; it is no window of its own any more. It lists the last run: a
summary ("12 findings from 2 plugins", shown only once a run has finished), filters by severity
(error, warning, info), plugin and view, and per finding its message, the breakpoints it occurs
in ("only in mobile, tablet") and a **Help** link to the rule's page. **Select a finding** and the
element is highlighted in every view where it occurs. **Run checks** in the panel starts a new
run.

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
("The check plugin a11y-axe failed in mobile: … Its findings are missing."), and the same goes
to the log.

An AI agent runs the same with the MCP tool `checks_run` and gets the findings as the answer,
with each plugin × view job (done with its count, failed with its code and the parameters of its
sentence, skipped with the reason), the skipped views and whether the run was cancelled; `checks_cancel` cancels the run in
progress. There is no tool for the progress of a running check; the panel shows it.

The [page's context menu](grid-and-views#the-pages-context-menu) has a **Checks ›** entry:
**Run all checks** for every view, then one entry per check plugin - SEO, Lighthouse,
Accessibility (axe), PWA check, Coverage, Error report - for the view you right-clicked, and
**Web Vitals overlay** and **Analyze breakpoints**. A plugin that is off or not trusted is not
listed.

## Findings

A finding names its plugin and rule (`visual-regression.differs`), a severity, a message, the page
URL, the views, and where it applies the element's selector. Its **id is stable**: the same
problem on the same page gets the same id in the next run, so you can follow it over time.

Each run is saved as `.rbrowser/out/checks/<run-id>/findings.json` (the format is
`schema/findings.v1.json` in the repository), with the plugin × view pairs it did not check under
`skipped` ([above](#while-the-checks-run)); the last **Runs kept** (`checks.keepRuns`, 10) stay.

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
project turned off, and which, so nothing disappears unnoticed.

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
| Visual regression | `⌘ C R` | Views that differ from their baselines | [Visual regression](visual-regression) |

When two plugins find the same problem at the same element - a missing alt text found by the SEO
check, the accessibility check and the outline - the Findings panel shows **one** finding.

## Accessibility (axe)

`⌘ K A` (or `⌘ K K`) runs [axe-core](https://github.com/dequelabs/axe-core) 4.14.0, bundled with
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

`⌘ K L` runs [Lighthouse](https://developer.chrome.com/docs/lighthouse) 13.6.0 once **per Chromium
breakpoint**, each with that breakpoint's size, pixel ratio, mobile setting and user agent, one
after another. Lighthouse runs in a headless browser of its own, so your views do not navigate.
Failed audits (a score below 0.9) become findings per breakpoint; audits that name elements give
one finding per element.

The **Lighthouse** panel (`⌘ X P`) shows a card per breakpoint with a score tile per category (0
to 100, coloured by its rating) and the change since the last run as an arrow; **Run** and
**Cancel** are in its header. **Open the page** opens the measured page (only an `http` or
`https` address) where **Open links in** (`ui.openLinksIn`) says - your browser by default. The HTML and JSON reports
are saved in `.rbrowser/out/lighthouse/<run>/<breakpoint>.html` and `.json`. In a `⌘ K K` run
Lighthouse measures each Chromium view without saving reports.

**Needs:** the Node runtime (**Settings › Engines › Node runtime**) and a Chromium-based browser
for Lighthouse to run in. rBrowser looks for Playwright's Chromium, then an installed Google
Chrome, then Microsoft Edge, in your user profile and in the machine-wide program folders.
**Lighthouse browser** (`engines.lighthouseBrowserPath`, Settings › Engines › Node runtime) names
one instead: the full path of an existing program, or empty to search. A browser set there is used
as it is; if it is missing, the run says so rather than taking another. The diagnostics log shows
`lighthouse: browser <path>` or `lighthouse: no browser found; looked at: …`.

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
(`lighthouse.throttling`: simulated by default, applied in the browser, or none)
([reference](settings#lighthouse)).

**MCP:** `lighthouse_run` (optional `breakpoints`, `categories`, `url`) answers the scores and the
report paths; a `url` must be on a site the views show unless **Lighthouse on any address**
(`plugins.lighthouseAnyUrl`) is on ([Plugins](plugins#what-a-plugin-may-do)); `lighthouse_status` the run going on and the last scores; `lighthouse_cancel` stops
it.

**Limits today:**

- The package does not contain Lighthouse itself yet, so a run there fails; it works in a
  development build.
- Lighthouse's browser has its own profile: a page behind a login is measured logged out.
- Firefox and WebKit breakpoints are skipped with the reason.
- Old runs stay in `.rbrowser/out/lighthouse/` until you delete them.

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
file reported** (`coverage.minBytes`, 10 KB), **Unused share reported** (`coverage.unusedPercent`,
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
its findings appear in every view that shows it.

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

## Write a check

A check is a plugin of the kind `check-plugin`: it gets the page of each view and returns findings
in the shared format. See [Plugin development](plugin-development) and the SDK template
`sdk/templates/check`.
