# Grid and views

rBrowser shows your site in **views**, one Chromium view per breakpoint, all in one window. A
project opens them on the [canvas](layouts#canvas), rBrowser's built-in layout mode, which
places the views itself until you move them; `⌘ L G` or a grid preset as the start preset
([Layout presets](layouts#layout-presets)) shows them in the **grid** this page describes.
The toolbar sits above the views and never covers one.

## The grid comes from the project

The grid is the `layout` of `.rbrowser/config.json` (see [Configuration](configuration)):

```json
"layout": {
  "columns": 3, "rows": 2, "gap": 8,
  "cells": [
    { "breakpoint": "desktop", "col": 1, "row": 1, "colSpan": 2 },
    { "breakpoint": "mobile",  "col": 3, "row": 1, "rowSpan": 2, "zoom": 0.5 },
    { "breakpoint": "tablet",  "col": 1, "row": 2 }
  ]
}
```

- `columns`, `rows` and `gap` (pixels between cells) set the grid; each cell names a breakpoint
  and its place (`col`, `row`, from 1) and may span columns or rows.
- A cell outside the grid, two cells on the same place or an unknown breakpoint is an error
  that names the cell.
- **Edit the file while rBrowser runs**: the grid is rebuilt 300 ms after the last save of
  `config.json` or `config.local.json`, without a restart, and views whose cell did not change keep their page.
  `⌘ , R` reloads the config by hand.

## Each view is a real breakpoint

A view renders the page at its breakpoint's **real width** - a 1440 px desktop layout stays
1440 px wide (`window.innerWidth` is 1440) - and scales it down into the cell. Width, height,
pixel ratio and touch come from the breakpoint; the viewport height fills the cell, so no view
shows an empty band.

Clicks, wheel and keys in a scaled view reach the element under the mouse pointer.

## Zoom

| Keys | Command | What it does |
| --- | --- | --- |
| `⌘ V Z` | `view.zoom_fit_all` | Every cell back to *fit* (the default) |
| `⌘ V I` | `view.zoom_in` | The active cell one step larger |
| `⌘ V O` | `view.zoom_out` | The active cell one step smaller |

The steps are 25, 33, 50, 67, 75, 90 and 100 %. A cell can keep a fixed zoom in the config
(`"zoom": 0.5`, from `0.25` to `1`); without it, the cell takes **Settings › Layout › Zoom**
(`grid.defaultZoom`, *fit* by default). Layout presets, focus mode and zoom to fit for the whole
grid are on [Layouts](layouts). In the main menu these keys are ≡ › View › View scale ›;
the scale changes how large a view is drawn, never the page's width or its breakpoint.
`⌘` is the leader `Ctrl+Shift+Space` (see [Keyboard shortcuts](shortcuts)).

### Page zoom in a view

The zoom above scales a cell. The **page zoom** is Chromium's own zoom of the page inside a view,
as in Chrome - and it changes the CSS width the page sees, so the breakpoint applies differently.

| Keys | Command | What it does |
| --- | --- | --- |
| `Ctrl+0` in a page, `⌘ V Home` | `view.page_zoom.reset` | The page back to 100 % |
| `Ctrl+Plus` in a page, `⌘ V Up` | `view.page_zoom.in` | One of Chromium's steps larger (up to 500 %) |
| `Ctrl+Minus` in a page, `⌘ V Down` | `view.page_zoom.out` | One step smaller (down to 25 %) |

`Ctrl+0`, `Ctrl+Plus` and `Ctrl+Minus` act while the focus is in a page; on the canvas board
`Ctrl+0` stays the canvas zoom. **Ctrl + mouse wheel** over a page zooms it as well. In a
plugin panel these keys and Ctrl + mouse wheel zoom neither the panel nor rBrowser's interface
(the [screenshot editor](screenshot-editor) zooms its image with Ctrl + mouse wheel).

**The zoom badge.** A zoomed view shows its level - *110%* - at the right of its label strip;
its tooltip says that the breakpoint applies differently, and a click sets the page back to
100 %. At 100 % there is no badge. The labels of the canvas board show it the same way, beside
the engine badge; there Enter or Space on the focused badge sets the page back to 100 % too.

Chromium keeps a page zoom **per site**: views of one session that show the same host zoom
together.

**Firefox views.** A Firefox view's cell holds a Chromium stand-in, and that is what the page
zoom sets: `Ctrl+0`, `Ctrl+Plus` and `Ctrl+Minus` - with the focus in its cell or in
Firefox's own window -, the commands and `view_page_zoom` zoom it like a Chromium view, its badge
shows the level, and **Zoom every view together** takes a zoom made there to every view.
Firefox's own window keeps the zoom Firefox gives it on those keys and on `Ctrl` + mouse wheel:
rBrowser can neither set nor read it, so a zoom made in another view or over MCP does not reach
Firefox's window. The keys in Firefox's window reach rBrowser only while it reports input for
sync - with sync off, or **Firefox leads the sync too** (`engines.firefox.syncSource`) off, they
zoom Firefox's window alone. WebKit views do not zoom.

Under **Settings › Layout › Zoom**:

| Setting | Key | What it does |
| --- | --- | --- |
| **Zoom keys in a page** (on) | `views.pageZoom.keys` | `Ctrl+0`, `Ctrl+Plus` and `Ctrl+Minus` zoom the page; off, the keys reach the page, and the commands and the badge stay |
| **Zoom with Ctrl and the wheel** (on) | `views.pageZoom.wheel` | Off, rBrowser puts a zoom the wheel made back at once |
| **Zoom every view together** (off) | `views.pageZoom.sync` | A page zoom applies to every view at once |
| **Keep the page zoom on reload** (on) | `views.pageZoom.keepOnReload` | Off, every load starts at 100 % |

**MCP:** `view_page_zoom` (`target`: `"all"`, a view or a breakpoint; `level`: a factor from
0.25 to 5, `"in"` or `"out"`, 100 % when absent).

## The active view

Above each view a narrow **label** names the breakpoint and its size, with the pixel ratio when
it is not 1 (`Mobile  393 × 852 @3x`). A **click into a view** makes it the active one - the
view you work in leads [sync](sync) - and so does a click on its label (a click on the
active view's label opens the quick pick below); `⌘ V ]` and `⌘ V [` move to the next and previous view. The
active view is the one the zoom keys and the breakpoint keys act on. Input that sync replays into
the other views never moves the active view.

Beside the name, the label strip shows:

- **The address** of the view while it is not the active view's address - a view with its own
  navigation, a view that could not follow, every view while sync is off. Hover for the whole
  address; a click makes the view the active one - in a view with its own navigation, it opens
  the view's [own address field](sync#a-view-on-its-own-page).
- **The engine badge** at its right end, which for a Firefox or WebKit view also names the
  window's state (**Engine badge** below).

The view's Web Vitals stand in the [vitals bar](#the-vitals-bar) under the view.

Under **Settings › Layout › Grid**:

| Setting | Default | What it does |
| --- | --- | --- |
| **Engine window state in the engine badge** (`ui.cellLabel.engineStatus`) | on | The state of a Firefox or WebKit view's window in its engine badge; off, the badge names the engine only |
| **Address in the label strip** (`ui.cellLabel.address`) | When it differs from the active view | **When it differs from the active view**, **Always** or **Off** |
| **Address field for a decoupled view** (`ui.cellLabel.addressEditable`) | on | A click on a decoupled view's address opens an address field for that view ([Sync](sync#a-view-on-its-own-page)) |

In canvas mode the board's labels show the same pieces beside the name, with the same settings:
each is a button you can reach with Tab, its details are its tooltip, and a click (or Enter or
Space) does what it does on a grid strip.

## Change the size of a view

To try a view at another breakpoint, or at the edge of one (767 ↔ 768 px), change its size
without touching the config. Width, height, pixel ratio, touch, user agent and the rest of the
breakpoint's emulation change at once; **the page does not reload**, so its state stays, and sync
stays on. The label strip shows the new name and size for a moment
(**Settings › Keyboard Shortcuts › Behaviour**, `breakpointShortcuts.overlayMs`; 0 switches it
off).

| Keys | Sets the active view to |
| --- | --- |
| `Ctrl+Shift+1` … `Ctrl+Shift+9` | Breakpoint 1-9, in the order of the config (also `⌘ V 1` … `9`) |
| `⌘ ]` / `⌘ [` | The next / previous breakpoint by width |
| `⌘ .` / `⌘ -` | One pixel wider / narrower |
| `⌘ 0` | The breakpoint of its cell again |
| `⌘ B 1` … `⌘ B 9` | A CSS breakpoint the [breakpoint analyser](breakpoint-analyzer) found |
| `⌘ V S` | A size you type: `500x800`, or `500x800@2` with a pixel ratio |

**The active view** - the one the others follow - has its label strip drawn solid in the accent
colour with a **●** before its name, in the grid, focus, horizontal and split layouts (the canvas
marks its label the same way), so it shows without telling colours apart. A
click on another label makes that view the active view. **Mark the active view**
(`ui.highlightActiveView`, Layout › Grid, on) switches the colour off.

**Quick pick.** Click the label strip of the active view: a menu lists the project's
breakpoints, the [device presets](emulation), the detected CSS breakpoints and
**Custom size…**, which opens the same size field as `⌘ V S` above the toolbar (Enter sets it,
Escape closes it).

**Engine badge.** The right end of every label strip - and of every label the canvas board draws -
names the engine the view runs on: **Chromium**, **Firefox** or **WebKit**. Click it (or press
`⌘ B E` for the active view, or run *Choose the engine of the active view* from the palette)
and a menu offers the three engines, the current one ticked; an engine that cannot run (Firefox
not found, WebKit not downloaded) is dimmed with the reason; on the canvas board its badge
carries a warning sign, and the badge's name gives the reason. Your choice becomes the engine of
the view's breakpoint: rBrowser writes `breakpoints[].engine` into `config.local.json` (yours,
not checked in; an AI agent may ask for `config.json` with `views_set_engine { file: "project" }`),
reads the config again and the view follows - Firefox and WebKit in their external windows
(or, with the experimental **Views in their cells** on, over the cell; see [engines](engines)). A
project without `layout.cells` gets its computed grid written beside the engine, so the view
keeps its cell. When `config.local.json` already names an engine for that breakpoint, a write
into `config.json` changes nothing on screen; the status bar says so. **Engine badge**
(`ui.engineBadge`, Layout › Grid, on) hides the badges; the chord and the palette still open the
menu under the strip.

For a Firefox or WebKit view the badge names the engine and its window's state in one -
`Firefox · window closed`, `Firefox · in its cell`, `WebKit · engine stopped` - and its tooltip
gives the state's details first, then the badge's own. A badge whose engine cannot run stays
dimmed and its tooltip names the reason. The badge's menu then starts with the row the state
calls for - **Open again** (a closed window), **Restart** (a stopped or failed engine) or
**Show window** (a window of its own) - above the engines to choose from. The canvas board's
labels show the same badge. With the engine badge hidden, the state stands in the label strip on
its own (`Firefox: window closed`), and a click on it does what that row does. **Engine window
state in the engine badge** (`ui.cellLabel.engineStatus`, on) switches the state off; the badge
then names the engine only ([engines](engines)).

**A new view instead.** Hold the **new-view modifier** (**Settings › Keyboard Shortcuts ›
Behaviour**, `breakpointShortcuts.newViewModifier`: `Shift` or `Ctrl`, none by default) while
you choose in the quick pick, or while you press a breakpoint's own shortcut, and rBrowser opens
a new view with that size; the active view stays as it is. `Ctrl+Shift+1…9` already hold both
modifiers, so they always change the active view. `Alt` is not offered: together with `Ctrl` it
is AltGr on German, French and Spanish keyboards and would swallow characters such as `@` or `{`.

**A key per breakpoint.** A breakpoint can carry a shortcut of its own in the config:

```json
{ "id": "edge", "label": "Edge", "width": 768, "height": 1024, "shortcut": "Ctrl+Shift+F9" }
```

rBrowser checks it when the project loads and after every change of the config. A key that is
reserved (`Alt+M` is a page's `accesskey`), malformed, a leader chord, already taken by a
command or claimed by two breakpoints is not used; a warning names the breakpoint and the
reason. A command's key always wins over a project's key. Free keys are
listed on [Keyboard shortcuts](shortcuts).

## Add and remove views

> **Built for 0.8, not accepted on Windows yet.**

Not every breakpoint has to be open all the time. **Remove** a view and only the view closes;
its breakpoint stays in the config, and you **add** it again later - or add a view of a new size.
Which views are open is your selection, kept in `.rbrowser/config.local.json` as `layout.hidden`
(the breakpoints whose views are closed), so a restart opens the same views, and a
[layout preset](layouts#layout-presets) can carry it (`hidden`). The last open view cannot
be removed.

| Keys | Command | What it does |
| --- | --- | --- |
| `⌘ V +` | `view.add` | Add a view: one of the hidden breakpoints, or all of them |
| `⌘ V -` | `view.remove` | Remove the active view; a pop-out window or external engine window closes with it |
| `⌘ V *` | `view.add_size` | **New size…**: a list that starts with **Custom size…**, then the sizes (the hidden breakpoints and the widths the breakpoint analysis found) and every device preset, complete from its first open; type `1440x900` or `1440x900@2` straight into it and it offers **New view: 1440 x 900**. Custom opens a bar above the toolbar for a size and a name; Enter writes a breakpoint of that size into `config.local.json` and opens its view, and a refused input says why in the status bar |

After the leader the typed character counts, so `+` and `*` work with or without Shift.

**The view menu.** Click the label strip of the active view (the [quick pick](#change-the-size-of-a-view)
is in it too), or right-click the label strip of any view, in every layout: **Remove view**,
**Set as active**, **Size…**, **Engine** and **Pop out into its own window** or **Back into the
grid**; on the canvas also **Center on this view**; after a separator the check entry **Breakpoint
bar under every view**. A right-click does not make the view active;
the entries act on the view you clicked. The menus are the system's own, so they open in front
of the views.

**The add menu.** The toolbar's **+** (*Add view*, with the number of hidden breakpoints) beside
the layout mode buttons, the label of an empty cell, or a right-click on the free canvas: **Add
view ›** with an entry per hidden breakpoint, **Add all** and **New size…**; on the canvas also
**Zoom to fit** and **Center here**, and a view added there opens at the point you clicked. With
every breakpoint open the menu says **All breakpoints are open**. The toolbar's **+** ends with
**Devices & engines**: the Android devices, the adb download, Safari and iOS, as in
[≡ › Devices & engines](toolbar#devices-and-engines).

**What the layout does.** A grid with explicit `layout.cells` keeps the slot: the cell stays
empty under a `hidden: <label>` entry that opens the add menu. A computed grid, the horizontal
row and the split flow anew; the canvas keeps every view's place; focus mode skips the hidden
breakpoints. A breakpoint new in the config is open. See [Layouts](layouts).

**View menus** (`ui.viewContextMenu`, Layout › Grid, on) switches the label-strip and canvas
menus off; the **+** button, the keys, the palette and MCP stay. **Devices in "New size…"**
(`ui.newViewSize.devices`, Layout › Grid, on) leaves the device presets out of the list.

AI agents use `view_add` (`breakpoint`: a hidden breakpoint id or `"all"`; on the canvas `x`,
`y`), `view_remove` (`target`; refused for the last view) and `view_add_size` (`width`,
`height`, optionally `name` and `dpr`, or `device` for a device preset); each answers the
breakpoints still hidden. A size under a name that already exists answers the existing
breakpoint when the size is the same and is refused when it differs.

## The breakpoint bar

> **Built for 0.8, not accepted on Windows yet.**

Under every view a thin strip, the **breakpoint bar** (settings keys
`ui.viewFooter.*`), says what the view stands for. By default it names two things -
the widths the page's step holds for, and the page's class for them - since the header above the
view already shows the breakpoint's name and the view's size:

```text
768-1023px | md
```

- **Range** - from which width to which the page's current **step** holds: from the media query
  boundary at or below the view's width up to one pixel below the next one, whatever kind each
  boundary is. On a mobile-first page with only `min-width` queries, `768-1023px` ends one pixel
  before the next `min-width`; a `max-width: 767px` ends a step at 767. Until the page has been
  read, the breakpoint bar names the breakpoint's own range from the config instead: from its width up to
  one pixel below the next larger breakpoint, the smallest from `0`, the largest open
  (`1440-∞px`).
- **Framework** - the page's class for the width (`md` with Tailwind or UnoCSS), when the
  [breakpoint analysis](breakpoint-analyzer) (`⌘ B A`) recognised the framework; without
  one the field is left out. The names come from the project as Analyze Breakpoints reads them:
  with **Scan project files** (`analyzer.static`, on) the bar also reads the project's Tailwind,
  UnoCSS (`uno.config.*`, `unocss.config.*`), Bootstrap, SCSS and Less sources, so wide views get
  their class too (`2xl`, `3xl`), and a project that moves the names off Tailwind's widths gets
  its own names, not Tailwind's.

Three more fields can be switched on in **Breakpoint bar fields** (`ui.viewFooter.fields`), always shown
in this order: **Breakpoint** (its id, first), **Size** (width, height and pixel ratio, after the
range) and **Queries** (the step's ends as `min-width` and `max-width`, after the size).

rBrowser reads the media queries from the page each view has loaded, shortly after every load; it
requests nothing a second time and writes nothing to the project. A stylesheet from another
origin that the page itself may not read is left out, and the tooltip says how many were. What
the breakpoint analysis found counts as well.

The strip has the breakpoint's colour, so the same breakpoint looks the same in every layout, on
the canvas and in a [window of its own](#pop-a-view-out-at-its-real-size). rBrowser picks a
colour per breakpoint; give one its own in Settings › Breakpoints, or with `color` in the project
config. It applies when saved, and the text turns black or white, whichever reads better on the
colour (a contrast of at least 4.5:1):

```json
{ "id": "md", "width": 768, "height": 1024, "color": "#22c55e" }
```

Only `#rrggbb` is taken; anything else is reported as a config problem.

In a narrow view the strip breaks between two fields into a second line and takes 36 px; what
two lines cannot hold is cut at the end and stands whole in its tooltip. The text is centred.
Each breakpoint bar takes its height from its own view, so the cells of a row keep their bottom edge.
Resizing a popped-out window or zooming the canvas updates the lines. **Breakpoint bar in a narrow view**
(`ui.viewFooter.wrap`: `auto` or `never` for one line) and **Breakpoint bar text alignment**
(`ui.viewFooter.align`: `center` or `start`) are under Layout › Grid.

The breakpoint bar takes 18 px a line from the bottom of the view, and **never more than half of the
view**: in a low view - on a canvas zoomed far out, say - the second line goes first, then the
strip itself, and it comes back as soon as the view is tall enough. What it takes is the view's
room (the page is laid out that much lower), so nothing of the page lies under it. A popped-out
window is 18 px taller instead, so its page keeps the real size. A view whose chosen fields all
have no value shows no breakpoint bar.

| Setting | Default | What it does |
| --- | --- | --- |
| `ui.viewFooter.visible` (Layout › Grid, *Breakpoint bar under every view*) | on | Off gives the views their height back |
| `ui.viewFooter.fields` (*Breakpoint bar fields*) | range, framework | Which parts the strip names |
| `ui.viewFooter.analyze` (*Read the page's media queries for the breakpoint bar*) | on | Off, the breakpoint bar names the ends of the breakpoint's range, or what Analyze Breakpoints found |

`⌘ O B` (`ui.view_footer.toggle`) switches the breakpoint bar, and so do the **Breakpoint bar
under every view** switch in the [toolbar](toolbar) and the check entry **Breakpoint bar under every view** - ticked
while the breakpoint bar is shown - set apart at the end of the view menu and of the label strip's size
list, and in the [page's context menu](#the-pages-context-menu). AI agents read the range of every view
from `views_list` (`range { from, to }`, `to: null` for the largest) and switch the breakpoint bar with
`settings_set` on `ui.viewFooter.visible`.

## The vitals bar

Below the breakpoint bar, under every view, the **vitals bar** shows the view's Core Web
Vitals - LCP, CLS and INP - each with the shape of its rating (a circle for good, a square for
needs improvement, a triangle for poor), not only a colour:

```text
● LCP 1.84 s  ▲ CLS 0.30  INP –
```

A dash marks a vital not measured yet, so the bar keeps its place while a page loads. A view that
uses much CPU or memory says so beside the vitals (`▲ CPU high`, `▲ Memory high`).

- The tooltip lists all five vitals (LCP, CLS, INP, FCP and TTFB) with their ratings in words.
- A click marks the element behind the worst-rated vital in the view, when the page reported
  one; otherwise it makes the view the active one.
- It shows in every layout - grid, focus, horizontal, split and canvas - and at the bottom of a
  view in a [window of its own](#pop-a-view-out-at-its-real-size). The view gives it 18 px of its
  height (scaled with Windows' text size); no view overlaps another. It shares the breakpoint
  bar's room of at most half the view: in a low view the breakpoint bar's first line stays
  longest, then the vitals bar, then the [Lighthouse bar](#the-lighthouse-bar), then the
  breakpoint bar's second line.
- A vital the view's engine never measures (CLS in Firefox) is left out of the bar, its reason
  in the tooltip; a view that can measure none of them (WebKit) shows no vitals bar.
- It needs [Web Vitals](inspecting#web-vitals-and-resources) measured (`vitals.enabled`,
  `⌘ D C`), or the resource readings for the warning.

It is on by default. Switch it with **Vitals bar under every view** (`ui.viewFooter.vitals`,
Layout › Grid), `⌘ O W` (`ui.vitals_bar.toggle`), or the check entry **Vitals bar under every
view** beside **Breakpoint bar under every view** - at the end of the label strip's view menu
and size list, in ≡ › View and in the [page's context menu](#the-pages-context-menu). Switching
it on that way also switches measuring the Web Vitals on (`vitals.enabled`) when it was off; the
status bar says "Vitals bar on; Web Vitals measuring switched on for it". The setting
`ui.viewFooter.vitals` switched in the settings does not; measuring is switched with **Measure
the Web Vitals or stop measuring** in ≡ › DevTools (`⌘ D C`, `debug.vitals`) or the setting
**Show Web Vitals** (`vitals.enabled`). AI agents switch the bar with `settings_set` on
`ui.viewFooter.vitals`; `view_metrics` reads the vitals either way.

## The Lighthouse bar

Below the vitals bar, under every view, the **Lighthouse bar** shows the four category scores of
the newest [Lighthouse](checks#lighthouse) run of the page the view shows, at the view's
breakpoint - Performance, Accessibility, Best Practices and SEO:

```text
■ 72 Performance  ● 96 Accessibility  ■ 81 Best Practices  ● 100 SEO
```

Each score is a gauge in Lighthouse's colour - red for 0-49, orange for 50-89, green for 90-100 -
with the shape of its rating in front (a triangle, a square, a circle), so the rating never rests
on the colour alone. In a narrow view the category names are short (`Perf`, `A11y`, `BP`, `SEO`)
or left out, the scores always stay.

- **Which run.** The newest run that measured the view's breakpoint on the page the view shows
  now - the address it asked for or the one it ended at after a redirect, compared without the
  `#fragment`. A view on another page, or at a breakpoint the run did not measure (Lighthouse
  measures Chromium views only), has no Lighthouse bar until a run measured it. A run of only
  some categories (`checks.lighthouse.categories`) shows those.
- **Tooltip and click.** The tooltip names when the run was made, in local time, and every score
  with its rating in words. A click opens that run's report for the view's breakpoint in the
  report window, as **Open report** in the Lighthouse panel's history does.
- **When it changes.** After every Lighthouse run, deleted run or retention, the bars follow at
  once. Only a trusted project's runs are shown, read from `.rbrowser/out/lighthouse/`.
- **Room.** The bar is a line of the same strip as the breakpoint bar and the vitals bar; the view
  gives it 18 px of its height (scaled with Windows' text size). In a low view the breakpoint
  bar's first line stays longest, then the vitals bar, then the Lighthouse bar, then the
  breakpoint bar's second line.

It is on by default. Switch it with **Lighthouse bar under every view**
(`ui.viewFooter.lighthouse`, Layout › Grid), `⌘ O Q` (`ui.lighthouse_bar.toggle`), or the check
entry **Lighthouse bar under every view** beside the other bars - at the end of the label
strip's view menu and size list, in ≡ › View and in the
[page's context menu](#the-pages-context-menu). AI agents switch it with `settings_set` on
`ui.viewFooter.lighthouse`; `lighthouse_reports` reads the scores of every run either way.

## Pop a view out at its real size

> **Built for 0.8, not accepted on Windows yet.**

In the grid every view is scaled into its cell, so a 1920 px desktop layout is only ever seen
smaller. **Pop it out** to see it at its real size: the view moves into a window of its own at
zoom 1, one CSS pixel per screen pixel of the breakpoint's width.

| Keys | Command | What it does |
| --- | --- | --- |
| `⌘ V X` | `view.pop_out` | Pop the active view out into its own window; a view that is out already comes to the front |
| `⌘ V V` | `view.pop_in` | Put the active view back into the grid and close its window |

Right-click the page, or open the view menu on its label strip: both offer **Pop out into its own
window**, and in the popped-out window **Back into the grid**. Closing the window puts the view
back too, at its cell's zoom.

It is the **same view**, moved, not a copy: it keeps its view id, page, session, emulation and
[sync](sync) - scrolling and clicking in the grid reach it, and the other way round. MCP
tools with its `target` act on it as before, and `views_list` reports it as `detached`. The
window's title names the view and its size, `Desktop · 1920 × 1080`; it can be resized,
maximised and minimised like the main window. Cell zoom, the zoom keys and `emulation.scale` do
not apply in the window. Firefox and WebKit views are windows of their own already; with the
experimental **Views in their cells** on, *Pop out* takes such a window out of its cell and *Pop
in* puts it back.

**The cell it leaves.** By default the grid keeps a **placeholder** in the cell ("Shown in its own
window. Click to bring it to the front."). With **Keep a placeholder in the grid** off, the other
views close the gap instead; in the [layout modes](layouts) the placeholder always stays.

**A window larger than the screen.** With **Fit the window to the screen** on (the default), a
breakpoint wider than your screen is shown at a zoom below 1 and the title says so (`at 75 %`,
"the screen is too small for the real size"); one that is only too tall keeps zoom 1 and its
height is cut to the screen ("height cut to fit the screen"). Switched off, the window keeps the
real size beyond the screen, with its title bar on the screen.

**Its place is remembered.** With **Remember the window's place and size** on, each breakpoint's
window opens where and as large as it was last closed (kept in `pop-out.json` in rBrowser's local
folder, never wider than the page). After a restart every view starts in the main window again.

The settings are under **Settings › Layout › Pop-out** (user settings):

| Setting | Default | What it does |
| --- | --- | --- |
| **Keep a placeholder in the grid** (`popOut.keepPlaceholder`) | on | The cell shows a placeholder; off, the other views close the gap |
| **Fit the window to the screen** (`popOut.fitToScreen`) | on | Cut a window larger than the screen to it, at a smaller zoom named in the title |
| **Remember the window's place and size** (`popOut.rememberBounds`) | on | Reopen each breakpoint's window where it was |

AI agents use `view_pop_out` and `view_pop_in` with a `target` (a view id or a breakpoint id; the
active view when absent).

## The page's context menu

> **Built for 0.8, not accepted on Windows yet.**

Right-click a page in a Chromium view: below Chromium's own entries (Back, Reload, Copy, …)
comes rBrowser's block, every entry for the view you clicked. A right-click does not make the
view active. The block is grouped like the [main menu](toolbar#the-main-menu) `≡`: its submenus carry the
main menu's names and stand in its order, and inside them the main menu's grouping holds
(Capture › Screenshot, Flows › Recorder). Not every main menu entry is here, only the ones for
the view you clicked. Inspect element and DevTools come first, flat; then the submenus:

| Entry | What it does |
| --- | --- |
| **Inspect element** | Opens DevTools for the view, where you docked them, and selects the element under the cursor in the Elements panel (`devtools.inspect_at`, `⌘ D S`; see [DevTools](devtools#inspect-an-element)) |
| **DevTools** | A check entry like the bars: checked while this view's DevTools are open; choosing it closes them, or opens them for this view |
| **View ›** | **Breakpoint bar under every view**, **Vitals bar under every view** and **Lighthouse bar under every view**: each shows or hides the [breakpoint bar](#the-breakpoint-bar), the [vitals bar](#the-vitals-bar) or the [Lighthouse bar](#the-lighthouse-bar) under every view, ticked while it is shown |
| **Layout ›** | **Analyze breakpoints** runs the [breakpoint analysis](breakpoint-analyzer) |
| **Sync ›** | Once sync runs: **Sync this view** and **Sync this view's navigation**, checked while on; choosing one turns it the other way for this view only; **Edit this view's address** for a decoupled view ([Sync](sync#a-view-on-its-own-page)) |
| **Emulation ›** | **Light**, **Dark** or **No colour scheme override**, **Reduced motion**, **Offline**, **Location…**, **Time zone…**, **CPU ›** (off, 2x, 4x, 6x or 20x slower; the view's factor checked, a factor set elsewhere listed too), **Text direction ›** (The page's own, Left to right, Right to left, Auto), **Pseudo-localisation** and **Reset emulation** for this view, and the same under **All views ›**; what is on is checked, under All views only when every view agrees ([Emulation](emulation)) |
| **Environments › Sessions ›** | When the project names sessions: the sessions, this view's checked; choosing one moves the view into it. **Clear a session's data…** asks to confirm, with this view's session chosen ([Environments and sessions](sessions-and-environments)) |
| **Capture ›** | **Screenshot ›**: This view (viewport), This view (full page), Element under the cursor, All views (viewport), All views (full page), Overview ([Screenshots](screenshots)), Compare in Chromium, Firefox and WebKit ([Engines](engines#compare-the-engines)). **Video ›**: Record this view / Stop recording, Record all views / Stop recording (all views) ([Video recording](video)). **Bug report of all views** ([Bug report](screenshots#bug-report)) |
| **Checks ›** | Run all checks (every view), then every check of the enabled check plugins for this view - among them the SEO check, the hreflang set, the parity of the views, llms.txt and security.txt, the fonts and the outline of every view, Lighthouse, Accessibility (axe), PWA check, Coverage, Error report, [HTML validation](checks#html-validation), [Structured data](structured-data), [Responsive images](responsive-images), [Consent check](consent-check) and the [width sweep](checks#width-sweep) (run, cancel) ([Checks and findings](checks)) |
| **Tools ›** | **Force state ›**: `:hover`, `:active`, `:focus`, `:focus-visible`, `:focus-within`, `:visited` and `:target` for the element under the cursor in this view, **Reset states**, and the same under **All views ›**; a state is checked while it is forced in the view, under All views only when every view has it ([DevTools](devtools#force-a-state)). With the plugins enabled: **Peek: hover inspector** (every view), **Raw view of JSON or XML** (this view) and **Fill forms ›** with valid or invalid values, in this view or all views, and **Take form as preset** ([Peek, Web Vitals, JSON viewer](inspecting), [Form autofill](form-autofill)) |
| **Flows ›** | **Run flow ›**: the project's flows, **Run all flows** and the Flows panel ([Flows](playwright-flows)). **Recorder ›**: start, pause or resume and stop recording, the checks **Check: element visible**, **Check: text visible** and **Wait for element** for the element under the cursor, **Play the last recording** and the Recorder panel ([Recorder](recorder)) |
| **Panels ›** | Findings, Sitemap, Videos and every plugin panel (Network, Console, Storage, …), opened for this view ([Console, storage, outline, snippets](devtools-panels)) |

A submenu with nothing in it is left out.

Below them stay **Do not sync the next click** ([Sync](sync)), **Pop out into its own
window** or **Back into the grid** ([above](#pop-a-view-out-at-its-real-size)) and **Remove view**
([above](#add-and-remove-views)).

An entry that cannot run now is **disabled, not hidden**: Inspect element, DevTools, this
view's screenshots and the raw view while the view has no DevTools session yet, Record this view
while another view records (one recording at a time), Run all checks while a run is on. A check
plugin that is off, or not trusted, is not listed.

An entry whose view or plugin went away while the menu was open says so in the status bar
instead of doing nothing.

**Inspect element opens DevTools** (`devtools.openOnInspect`, DevTools, on): off, Inspect element
neither opens nor moves DevTools; it is disabled unless they are open for the view. The MCP tool
`devtools_inspect_at` always opens them. **Emulation in the page's context menu**
(`ui.pageContextMenuEmulation`, Layout › Grid, on) off leaves the Emulation submenu out; Analyze
breakpoints stays under Layout.

**rBrowser entries in the page's context menu** (`ui.pageContextMenu`, Layout › Grid, on)
switches the block off: Chromium's menu then keeps only Do not sync the next click, Pop out /
Back into the grid and Remove view; the commands and their keys stay. Firefox and WebKit views
have no page menu of rBrowser's; their label-strip menu holds Remove view, Set as active and the
rest.

## One project per window

Each rBrowser instance opens one project, with a browser profile (cache, cookies, storage) of its
own. Two instances on two projects run side by side without sharing a cache. Start one with
`rbrowser open <folder>`; a second call for the same project goes to the window that is already
open (see [Command line](cli)).

## Sandbox

The views run in Chromium's sandbox. **Settings › Engines › Chromium/CEF › Sandbox** (or
`--no-sandbox` on the command line) switches it off for a machine where it does not start; leave
it on otherwise.
