# Console, storage, outline and snippets

DevTools inspect one view at a time. These panels show **every view side by side**, so a
difference between breakpoints stands out: a console error only on mobile, a cookie missing in
one session, a heading only the desktop layout shows.

The network panel has a page of its own: [Network panel, mocks and HAR](network-panel).

## Where the panels open

Plugin panels live **docked beside the views** - at the right by default, as a narrow icon rail
from the first start - or in a window of their own, never over the grid
([Dock the panels](#dock-the-panels-in-the-window)). Each panel's command opens the panels at that
panel; `⌘ X P` (`plugins.panels`) opens them with every panel as a tab of the side bar. `⌘` is the leader `Ctrl+Shift+Space` (see
[Keyboard shortcuts](keyboard-shortcuts)). Every command is also in the
[command palette](command-palette).

The plugin panels shown last stay loaded, hidden, so switching back to one is instant: three
besides the shown one by default, set in **Settings › Plugins › Installed plugins › Panels kept loaded**
(`panels.keepFrames`, 0-10).

| Keys | Opens |
| --- | --- |
| `⌘ P C` | Console |
| `⌘ P A` | Storage |
| `⌘ P O` | Outline |
| `⌘ P J` | Snippets |
| `⌘ P N` | Network |
| `⌘ D U` / `⌘ D A` | Vue DevTools / React DevTools for the active view ([below](#vue-and-react-devtools)) |
| `⌘ P F` | The [Findings](checks) of the last check run |
| `⌘ X P` | The plugin panels with all panels (Overlays, Lighthouse, Rulers and guides too) |

Every panel opens in the panels' content area and the side bar marks it - Rulers and guides,
the screenshot editor and the simulators too. Opened without a panel named, the panels start with
the first panel that is not one of those three. A panel with unsaved work (the screenshot editor,
Live CSS, Todo, Snippets, the API client, Load test) keeps it when you switch to another panel and back. A panel whose texts never arrive says "The
panel's texts did not arrive." with **Retry**.

**When a panel has to wait.** A plugin answers one call at a time, so a panel that asks while its
plugin is busy - a check run or Lighthouse in progress, say - waits for its turn instead of
failing, and says so: "Waiting for the plugin: a check run or another of its calls is still
running...". It waits up to ten minutes; the plugin's own time limit ends a call that hangs.

**Errors as sentences.** A failed call reads as one sentence with its reason, never as a code:
"The view did not answer in time; a running check or Lighthouse run may be holding it.", say.
Every plugin panel does so, the Vue and React DevTools aside. Every failure a panel shows is also written to rBrowser's log with its code and reason,
at most once a minute for the same plugin, call and reason, so a
[diagnostics ZIP](about#save-diagnostics) has it.

**Findings** is the first entry of the side bar: the [findings of the checks](checks#run-the-checks)
open there, floating or docked with the other panels, not in a window of their own.

**While the plugins load.** At the start the rail can be there before rBrowser has loaded its
plugins. Until then the panels show Findings and the line "The plugins are still loading; their
panels follow."; the plugin panels then appear by themselves, in the open panels and in the rail,
without closing or reopening anything, and what you have open stays open. The list follows later
changes too: a plugin's panels hidden in **Settings › Plugins** (`plugins.panelsHidden`) or a
project's plugins losing their [trust](workspace-trust) leave the side bar, and a panel
that was shown gives way to Findings. A list that fails for another reason says "The plugin
panels could not be listed." with the reason, never that no plugin offers a panel.

**The side bar** shows each panel with its icon and title. The button at its bottom (**Collapse
side bar** / **Expand side bar**) switches it to icons only, the title then in the tooltip; a
narrow dock shows icons only either way. **Panels side bar** (`panels.sidebar`, Settings ›
Plugins: `expanded`, the default, or `icons`) keeps the choice for the panels window and the dock.
A panel's icon comes from its plugin; a plugin that names none, or an icon rBrowser does not
bring, shows a puzzle piece.

**One look.** Every plugin panel is built with Nuxt UI like the rest of rBrowser - cards, tabs,
tables, switches and badges as in the settings - and shares one layout: the main action and icon
buttons with tooltips in the header, a status line with an icon, the same tables, badges and empty
and loading states, a question asked inline (never a dialog) before something is deleted. The
panels follow the app's theme (**Settings › General › Appearance › Theme**, `ui.theme`), not only
the system's light or dark mode, and stay usable at 400 px. Sizes and times read alike in every
panel and in the [Videos panel](video): bytes in decimal units as Chrome's DevTools write
them (`512 B`, `1.5 kB`, `2.4 MB`; 1 kB is 1000 bytes), times as `4.3 ms`, `12 ms` or `1.25 s`.
The one exception is the
[Vue and React DevTools](#vue-and-react-devtools): they are the frameworks' own DevTools and look
like them.

**Tabs in a panel.** A panel's tabs (PWA check, Outline, Network, Fonts, Storage, Coverage,
Console) stay in one row. When the panel is too narrow for all of them, or Windows' text size is
large, the row scrolls sideways - with Shift and the mouse wheel, a swipe, the arrow keys on a
focused tab, or the back and forward buttons that appear at its ends - and the chosen tab is
always scrolled into sight. No scroll bar shows beside the tabs.

**Links in a panel** (a finding's help page, Lighthouse's **Open the page**) open where **Open
links in** says (`ui.openLinksIn`, Settings › General › Appearance): your default browser, the
active view, or a question each time. A panel can open a link only when you click it.

### Dock the panels in the window

> **Built for 0.8, not accepted on Windows yet.**

**From the first start** the panels are docked at the right of the views and folded to their
**icon rail**: a narrow column of panel icons, Findings first, with the expand button on top
(below the views the rail is a row of icons). The views get their room from the first layout and
do not jump. **Click an icon** and the panels open at that panel, at the width they had last;
the first time, the expand button opens Findings. `⌘ P Z` opens them and folds them back to the
rail, and so does the **Plugin panels** switch at the right end of the [toolbar](toolbar)
when you switch it on (`ui.toolbar.panelsToggle`, off by default).

Open, the panels' header has the **Dock** menu: **Dock left**, **Dock below**, **Dock right** and
**Own window**, each with its icon and its shortcut, the position in effect ticked, and below them
**Hide the panels**; the button shows the icon of the position in effect. The header also has a
**collapse** button and a **Close** button, both icons with tooltips. Drag the bar between the
panels and the views to resize; each side keeps its own size. The views make room - nothing
covers them - and keep at least a quarter of the window, DevTools docked on the same side
included (the panels then sit outside). Undocking or docking again keeps the panel you are
looking at.

**Closing returns to the rail.** **Close** (the X, `⌘ P X`) and **collapse** both fold the panels
to the rail, so they are one click away; closing their own window brings them back docked as the
rail, at the side they were docked at before (else at the right). Hiding them completely is a
choice of its own: **Hide the panels** in the Dock menu, or **Closing the panels**
(`panels.closeTo`) set to `hidden`. Hidden panels come back as the rail when a command opens a
panel, or with `⌘ P Z` (and the toolbar switch, when it is on).

Only you unfold them. Asking for a panel - its menu entry, its shortcut or the command palette
(Videos, Findings, Recorder, Flows, any plugin panel) - opens folded or hidden docked panels at
their size, at that panel, and so does a check you start from the palette, a menu or its shortcut:
its findings open (see [Checks](checks#run-the-checks)). A panel opened by something else
while they are folded - a check an AI agent runs over MCP, another plugin command - stays folded,
and a dot marks its icon in the rail (and the toolbar switch, when it is on). Moving the dock to
another side keeps the fold.

**Their own window** stays a choice (**Own window**, `⌘ P ↑`, or `panels.dock` set to
`floating`); it never opens by itself at the start - panels left in their window start as the rail
at the right.

| Keys | Command | What it does |
| --- | --- | --- |
| `⌘ P ←` / `⌘ P →` / `⌘ P ↓` | `panels.dock.left` / `.right` / `.bottom` | Dock the panels there |
| `⌘ P ↑` | `panels.undock` | Into their own window |
| `⌘ P Z` | `panels.dock.toggle` | Open the panels, or fold them to the rail; also opens hidden panels and their own window |
| `⌘ P X` | `panels.close` | Close the panels: to the rail, or hidden, as `panels.closeTo` says |

Under **Settings › Plugins › Installed plugins**: **Plugin panels position** (`panels.dock`,
`right` by default; `left`, `bottom` or `floating`), **Docked plugin panels**
(`panels.dockState`: `open`, `rail` or `hidden` - the state now, kept across a restart),
**Plugin panels at the start** (`panels.dockAtStart`: `rail`, the default, `hidden`, or `last` as
they were left), **Closing the panels** (`panels.closeTo`: `rail` or `hidden`) and
`panels.dockSize.left|right|bottom`; a change applies to panels already open. AI agents use
`panels_dock` (`position`: `left`, `right`, `bottom`, `floating`, `closed` - to the rail or
hidden, as `panels.closeTo` says - or `hidden`; optional `size`, `collapsed`, `plugin`, `panel`);
without `collapsed` the fold stays as it is.

Panels run sandboxed, with no network access; **Settings › Plugins** can hide a plugin's panels
(`plugins.panelsHidden`). The [page's context menu](grid-and-views#the-pages-context-menu)
opens any panel under **Panels ›** for the view you right-clicked.

## Console

One console for all views. The console messages, uncaught exceptions and failed `fetch`/XHR
requests of every view are **one list, deduplicated**: the same message from four views is one
line with a dot per view that reported it and how often. Numbers and ids are ignored when
comparing, so `Failed at 375` and `Failed at 1280` are one message.

| Keys | Command | What it does |
| --- | --- | --- |
| `⌘ P C` | Show the shared console | Opens the panel |
| `⌘ D X` | Clear the shared console | Clears the list (for the panel, the command and MCP alike) |
| `⌘ D E` | Run a console command in the views | Runs the command line's expression |

The panel filters by level (errors, warnings, info, logs, debug, network), by view and by text:
each level and each view is a switch that says whether it is on, with its icon, its name and how
many messages it has. Every message shows its level as a badge with icon and word, how often it
came, its source and a dot per view; click it to unfold its stack trace in colour. The list stays
fast with thousands of messages, since only the lines on screen are drawn, and scrolls to the
very end. Its **command line** runs a JavaScript expression in every view or only the active one (**Run
in**); equal results of several views are one line naming the views. The expression runs in an
**isolated world**: it sees the page's DOM (`document.title`, `document.querySelectorAll(...)`),
not the page's own globals or frameworks - use [snippets](#snippets) with `@world main` for those.

JSON messages, stack traces, the command line and its results show in
[syntax colours](#syntax-colours); a string the page logged stays plain text.

**rBrowser's own messages.** What rBrowser's plugins report from inside a view - a failed request
of the rulers, say - never lands in the page's console, where it would pass for the page's own.
It goes to the rBrowser log and, with **rBrowser's own messages**
(`console.showRbrowserMessages`, off), into this console too, marked with the source
`rBrowser: <plugin>`; it never becomes a `console-error` finding. A plugin script that fails
shows here with its stack even with the setting off. The console keeps the newest 100 such lines
per plugin, and a closed view's lines go with it.

**Checks:** uncaught exceptions (`console.js-error`, an error) and `console.error` calls
(`console.console-error`, a warning) become findings when you run the checks (`⌘ K K`, see
[Checks and findings](checks)). While the [error report](checks#error-report) is
active, it is the one that reports an uncaught exception (`error-report.js-exception`), so the
Findings panel lists it once; the console reports its `console.error` calls only.

**Settings** under **DevTools & Debugging › Console** ([reference](settings#console)):
levels shown, messages kept per view (1000), **Clear on navigation** (`console.clearOnNavigate`,
on: a view's messages from before it loaded a new document or reloaded leave the list; a change
within the same document keeps them), which network requests appear
(failed ones by default), where commands run, **Commands over MCP** (`console.mcpExec`, off) and
**rBrowser's own messages** (`console.showRbrowserMessages`, off).

**MCP:** `sharedconsole_grouped` answers the deduplicated list (filters `levels`, `views`,
`search`, `limit`; `clear: true` clears afterwards). `sharedconsole_exec` runs an expression,
but only while a person has switched on `console.mcpExec`; an agent cannot switch it on. The
core's `console_logs`, `errors` and `network_requests` stay available
([MCP tools](mcp-tools)).

**Limits today:**

- Only Chromium views feed the console; Firefox and WebKit messages do not appear yet.
- A page's own messages and exceptions carry their source with line and column, but no stack
  trace yet. Only a plugin's page script that fails shows its stack (as `rBrowser: <plugin>`,
  whatever **rBrowser's own messages**, `console.showRbrowserMessages`, says).
- Clicking a message's source does not open DevTools yet.
- Message texts and URLs are masked like rBrowser's logs: tokens and passwords appear as `***`.

## Storage

Cookies, `localStorage` and `sessionStorage` of every view side by side: one tab per kind, a row
per cookie or key, a column per view, the columns grouped by session (views of one session share
cookies and `localStorage`). Rows whose value **differs** between views, or that a view **lacks**,
are marked.

- **Edit, add and delete** a value in one view or in all of them. The kinds are tabs (**Cookies**,
  **Local Storage**, **Session Storage**), each with a filter by name and by origin; the name
  column stays in place while you scroll sideways. A cell that differs, is missing or could not be
  read is tinted and says so in words. The editor is a card with a field per attribute - SameSite
  as a choice, HttpOnly and Secure as checkboxes - and **Save in this view**. **Delete in all
  views** asks first, in the panel, with the number of views ("Delete *name* in all 4 views?",
  **Delete everywhere** or **Cancel**). JSON values, and code in the value editor, show in
  [syntax colours](#syntax-colours).
- **HttpOnly cookies** are shown too (read through the DevTools protocol, not `document.cookie`).
- **Pin** a cookie or storage value: rBrowser sets it again after every navigation - storage
  values before the page's own scripts run. Pins are kept in
  `.rbrowser/out/storage-panel/pins.json`, which stays out of Git (a pinned value may be a token).
  **Pins apply only in a [trusted workspace](workspace-trust):** a repository could commit
  that file, so in an untrusted project no pin is read or applied, pinning is refused, and the
  panel says why.
- The list shows up to 1 MiB of rows, and a value's full text up to the 256 K characters a write
  may set.

**Settings** under **DevTools & Debugging › Storage** ([reference](settings#storage)):
refresh interval (2 s), show HttpOnly cookies, apply pinned values, and **Values over MCP**
(`storage-panel.mcpValues`, off).

**MCP:** `storage_get` answers the views' storage with the differences between them;
`storage_set` sets or deletes one entry. Values are user data: without `storage-panel.mcpValues`
`storage_get` answers names, attributes, lengths and which views agree - never a value - and
`storage_set` is refused. Only a person can switch it on. The panel works either way.

**Limits today:** Firefox and WebKit views are columns marked as not readable. Pins live in
`.rbrowser/out/`, not in a setting you could share.

## Outline

The structure of the page in every view side by side, in tabs: **Headings, Landmarks, Links,
Images, Forms, Focus** (the tab order), **A11y tree** (the accessibility tree) and **Custom**
(your own selectors), and two tabs over the breakpoints, **Breakpoints** and **Reading order**
(see [below](#breakpoints-and-reading-order)). An entry that shows only in some views is marked "only mobile, tablet";
one hidden everywhere says so. **Click** an entry and it is scrolled into view and highlighted in
every view; **Clear marks** removes the highlight.

Each tab has its icon and, where the outline's rules found something, the number of findings as a
badge in the colour of the worst of them (red for an error, amber for a warning, blue for a note);
the counts are there as soon as the panel opens, before you read the tab. A finding found in
several views counts once, as in the Findings panel. In a narrow panel the tabs scroll. A tab's
entries are a tree you walk with the arrow keys, each with a dot per view (named in words for a
screen reader), "only ..." and its findings as badges with their severity's colour and icon, and a
link's state as a badge.

Findings about the whole page - no `h1`, no `main` landmark - and content that no entry of the tab
lists (text outside every landmark) stand above the tree; **click** one to highlight it in the
views. **Only problems** (a switch in every tab with rules) keeps the entries with a finding;
"No problems in this section." says when there are none.

The panel's header holds its two actions, set apart from the tabs: **Refresh** (a plain icon
button) reads the views again, and **Clear marks** (a red icon button) is active only while
something is marked. **Check links** sits in the Links tab. One status line with an icon says the
most urgent thing - an error, reading the views, the link check, "Marked in 2 of 4 views.", views
without an outline, the number of findings in the tab or a cut list; an empty tab says "Nothing
in this section."

| Keys | Command | What it does |
| --- | --- | --- |
| `⌘ P O` | Show the outline | Opens the panel |
| `⌘ K O` | Check the outline of every view | Runs the outline's rules and the link check; the results go to the Findings panel |
| `⌘ B D` | Show the outline's differences between the breakpoints | Opens the panel at the **Breakpoints** tab |
| `⌘ B R` | Show the reading order of every view | Opens the panel at the **Reading order** tab |

**Check links** in the Links tab requests each link of the current page once (`HEAD`, then `GET`
if the server refuses `HEAD`; redirects followed), at most `outline.linkCheck.rps` requests a
second, and stops starting new ones after `outline.linkCheck.timeoutMs`. Links to this machine or
the local network from a public site are not requested. A link to the address of an environment
behind [Basic auth](sessions-and-environments#checks-that-fetch-the-page-themselves) is
requested with its stored credentials; without them the link is reported as asking for a
sign-in, not as broken.

**Checks:**

| Tab | Rule | Severity |
| --- | --- | --- |
| Headings | A heading level skipped (`h2` to `h4`) | Warning |
| Headings | More than one `h1` | Warning |
| Headings | No `h1` | Warning |
| Headings | The first heading is no `h1` while an `h1` follows | Note |
| Headings | An empty heading | Warning |
| Headings | A heading of only an image without `alt` | Error |
| Headings | A heading longer than `outline.headingMaxLength` characters | Note |
| Headings | A heading another view shows is missing or hidden in this view | Note |
| Landmarks | No `main`; more than one `main`, `banner` or `contentinfo` | Warning |
| Landmarks | A `banner` or `contentinfo` inside another landmark | Warning |
| Landmarks | Several `nav`, `aside`, `region`, `search` or `form` landmarks not told apart by their names | Warning |
| Landmarks | Visible content outside every landmark | Note |
| Landmarks | A landmark another view shows is missing or hidden in this view | Note |
| Links | A link without text; a broken link | Error |
| Images | An image without `alt` | Error |
| Forms | A form field without a label | Error |
| Focus | Moving to the next element jumps back against the visible order (up the page, or left on the same line) - where CSS reorders the page or a positive `tabindex` pulls an element forward (WCAG 2.4.3) | Warning |
| Breakpoints | An interactive element another view shows is missing or hidden in this view | Note |
| Reading order | A heading or interactive element comes first on the screen but after another one in the source, which screen readers and the keyboard follow - CSS `order`, grid placement, a reversed flex direction, absolute positioning (WCAG 1.3.2) | Warning |

The two rules over the breakpoints compare each view with the other views showing the same page:
"The heading "Promotion" shows in Desktop but not in Mobile." The focus rule leaves out elements
fixed or sticky on the screen and reads the page left to right. Where the accessibility or SEO
check finds the same problem at the same element (an `h1` missing, a skipped level, an empty
heading, the landmark rules, content outside the landmarks, images, link names, labels), the
Findings panel shows it once. Each rule is switched off, or its severity changed, under **Checks ›
Findings › Rule overrides** (`checks.rules`, `outline.<rule>`, such as
`"outline.heading-skip": "error"`); the Outline panel and `outline_get` show each finding at the
severity set for its rule, as the Findings panel does, and nothing of a rule set to `off`.

### Breakpoints and reading order

**Breakpoints** is the table element × breakpoint: every heading, landmark and interactive element
that some views show and others lack or hide, grouped by kind, with a dot per view and "missing in
Mobile, Tablet"; "Every view shows the same elements." when there is nothing. **Click** a row and
the element is highlighted in the views that have it. Which kinds are compared is
`outline.diff.elements` (interactive elements, headings, landmarks - all three by default).

**Reading order** lists per view the headings and interactive elements shown out of their source
order - "The *button "Buy"* comes first on the screen but after the *link "Details"* in the
source" - and the focus jumps of the Focus rule. **Click** a finding and both elements are
highlighted. A right-to-left page is read from the right. Boxes overlapping by up to
`outline.readingOrder.tolerancePx` CSS px (4) still count as one before the other. The
[tab order overlay](overlays#tab-order) draws the same reading order as arrows on the page.

**Settings** under **DevTools & Debugging › Outline** ([reference](settings#outline)):
custom selectors (such as `[data-cms-block]`), the longest heading before it is reported
(`outline.headingMaxLength`, 120 characters), the link check on or off, its pace and time limit,
the elements compared across the breakpoints and the reading order tolerance.

**MCP:** `outline_breakpoint_diff` (the table element × breakpoint, with `shown` and `missing` per
row) and `outline_reading_order` (per view the reading order and focus findings, the other
element's selector in `data.other`); both rules also run in `checks_run`. `outline_get` (the outline merged per entry with the views it shows in, or per view;
pick `sections`; the findings with severity, element and view, those over the breakpoints among
them; `findingsOnly` for the findings without the lists), `outline_check_links`, `outline_mark`
(highlight an entry in the views).

**Limits today:** the accessibility tree and the marking need Chromium; Firefox and WebKit views
give no outline, and in a check run (`⌘ K O`, `⌘ K K`) they are
[skipped for the engine](checks#while-the-checks-run).

## Snippets

JavaScript snippets you run in every view at once or in the active one; the results are joined
per view, as in the console.

| Keys | Command | What it does |
| --- | --- | --- |
| `⌘ P J` | Show the snippets | Opens the panel: list, editor, run |
| `⌘ D J` | Run the last snippet again | The same snippet in the same views |

Snippets come from three places:

| Source | Where | Runs |
| --- | --- | --- |
| **Yours** | **Settings › DevTools & Debugging › Snippets › Your snippets** (`snippets.library`, user settings) | In every project |
| **The project's** | `.rbrowser/snippets/*.js`, checked in | Only in a [trusted workspace](workspace-trust); `snippets.projectEnabled` switches them off |
| **Saved from the panel** | `.rbrowser/out/snippets/library.json` | Only in a trusted workspace |

A snippet's code is the body of an async function, so `return` and `await` work. Comment lines
at the top set its name and how it runs:

```js
// @name Feature flag on
// @description Sets the beta flag and reloads
// @world main        (main: the page's globals and frameworks; isolated, the default: the DOM only)
// @target all        (all or active)
// @timeoutMs 2000    (default snippets.defaultTimeoutMs, at most 9000)
localStorage.setItem('beta', '1');
location.reload();
```

The panel shows the list of snippets, with a search, beside a card with the editor: the name, the
code in colour, **Run in** (all views or the active one) and **Run** as the main action. Deleting a
saved snippet asks first, in the panel, and so does opening another or a new snippet over unsaved
changes (**Replace** or **Keep mine**). Each run is a card with a badge, the views and the value in
colour; an error reads as a sentence, its stack trace on request.

A snippet past its timeout is stopped and the view stays usable. A snippet whose header does not
read is listed with its error and never runs. The editor, the results and stack traces show in
[syntax colours](#syntax-colours).

**Settings** under **DevTools & Debugging › Snippets** ([reference](settings#snippets)):
your snippets, the default world, the default timeout (5 s), project snippets on or off.

**MCP:** `snippets_list` (with `withCode: true` the code too); `snippets_run` and `snippets_save`
run or save code, so they work only while **Settings › Security & Privacy › Allow evaluate**
(`mcp.allowEvaluate`) is on, and `snippets_save` only in a trusted workspace.

**Limits today:**

- Chromium views only; Firefox and WebKit views answer "not available".
- Snippets do not appear one by one in the command palette yet.
- A loop that keeps running after an `await` is not stopped by the timeout yet; reload the view
  to stop it.

## Syntax colours

> **Built for 0.8, not accepted on Windows yet.**

Wherever rBrowser shows code it colours it, offline and in both themes: the console's JSON
messages, stack traces, command line and results; the [network panel](network-panel)'s
bodies (by MIME type), headers and editable fields; the snippets' editor, results and stacks;
storage values and the value editor; and the [settings' JSON view](settings-window#the-json-view).
JSON, JavaScript, HTML, XML, CSS, HTTP headers and stack traces are recognised. Page content is
only ever shown as text, never run as markup. A text over 200 KiB stays in one colour with a
note.

**Syntax colours** (`ui.syntaxHighlight`, Settings › General › Appearance, on) shows all code in
one colour when off. The settings' JSON view also has a switch of its own,
`settings.jsonHighlight`; it needs both on.

## Vue and React DevTools

> **Built for 0.8, not tried in a browser yet.** The plugin `framework-devtools` is bundled;
> the panels, the highlight and React's profiler await the acceptance on Windows.

The Chrome extensions "Vue.js devtools" and "React Developer Tools" cannot run as a tab of
rBrowser's DevTools ([Chrome extensions](extensions)). rBrowser brings the **cores of both**
instead - `react-devtools-inline` and `@vue/devtools-kit`, both MIT - and shows them as panels
for the **active view**; nothing is installed or downloaded.

**The offer.** rBrowser probes every Chromium view's page for Vue 3 and React. While the active
view's page runs one, the [toolbar](toolbar) shows a **Vue DevTools** or **React DevTools**
button; click it, or press the key, and the panel opens.

| Keys | Command | What it does |
| --- | --- | --- |
| `⌘ D U` | `plugin.framework_devtools.vue` | Vue DevTools for the active view |
| `⌘ D A` | `plugin.framework_devtools.react` | React DevTools for the active view |

**One reload.** Both cores need a hook in the page **before** the framework's own script runs.
With the default `auto`, rBrowser registers the hook for the view's **next document** once the
probe found the framework, so the first time you **reload the view once**; the button's tooltip
and the panel's status line say so. With `on` the hook is in every page from the start and the
panel connects without a reload. The panel follows the active view: click another view's
label and it shows that page.

- **React**: the React DevTools frontend as you know it - components, props, hooks and the
  profiler.
- **Vue**, in tabs. **Components**: the tree with the selected component's state; selecting a
  component highlights it in the page, and **Scroll to component** brings it into view. The tree
  is one Tab stop: the arrow keys, Home and End move, Right opens a row or moves into it, Left
  closes it or moves to its parent, Enter or Space selects. Then one
  tab per inspector the page's plugins register with the kit - **Pinia** with each store's state
  and getters, the router's **Routes** - and **Router**: the current route with its params, query,
  matched records and meta, and every route. **Timeline** lists mouse, keyboard, component, Pinia
  and router events, recorded only while the tab is open (leaving it gives the page's own
  timeline switches back); warnings and errors are coloured, **Clear** empties it. Everything is
  read-only. A **production build** of Vue shows components only when it was built with
  `__VUE_PROD_DEVTOOLS__`; the panel says so.

Nothing leaves the view over the network: the backend in the page and the panel talk over DOM
events and the plugin bridge, so no port and no socket is opened. The page is not trusted, so the
bridge is bounded: the page script listens to a backend only while its panel is connected, drops
a message over 4 Mi characters, and the panel holds at most about 16 MB of a message arriving in
pieces, dropping the oldest for room.

**Settings** under **DevTools & Debugging › Framework DevTools** ([reference](settings#framework-devtools)):
**Vue DevTools** (`frameworkDevtools.vue`) and **React DevTools** (`frameworkDevtools.react`),
each `auto` (offer the panel once a page runs the framework; the default), `on` (the hook in
every page) or `off` (nothing is injected and nothing offered). **Vue timeline**
(`framework-devtools.vue.timeline`, on) shows the Timeline tab; off hides it.

**MCP:** `fwdevtools_active_view` names the view the panels follow; `fwdevtools_send` is the
panels' channel and works only while **Allow evaluate** (`mcp.allowEvaluate`) is on. The
component tree itself reaches the panel only; agents read the page with `snapshot` and
`evaluate`. `views_list` names per view the frameworks its page runs (`frameworks`: the version,
whether rBrowser's hook is in the document and whether the framework talks to it).

**Limits today:** Chromium views only; Angular and Svelte are not detected. The hook is
registered for the next document, so a page that loaded the framework before it needs the one
reload.
