# DevTools

Every view has the full Chromium DevTools: Elements, Console, Network, Sources and the rest.
They open for one view at a time, docked beside the grid or in a window of their own, and never
cover the toolbar.

To see the console, storage, network requests or page structure of **all views at once**, use
the plugin panels: [Console, storage, outline, snippets](devtools-panels) and the
[Network panel](network-panel).

## Where DevTools open

**Settings › DevTools & Debugging › DevTools mode** (`devtools.mode`) decides where:

| Value | Where |
| --- | --- |
| `docked-bottom` (default) | Docked below the grid |
| `docked-right` | Docked beside the grid |
| `window` | A window of their own: Chromium's native DevTools window |

The grid shrinks to make room for the dock and always keeps at least a quarter of the area. A
change of the setting moves open DevTools at once, without a restart.

## Keys and MCP

| Keys | Command | What it does |
| --- | --- | --- |
| `⌘ D D` | `devtools.toggle` | Opens DevTools for the active view, or closes them |
| `⌘ D V` | `devtools.open` | Opens DevTools for a view (the active one without a view id) |
| `⌘ D W` | `devtools.dock_cycle` | Moves DevTools to the next place: below, beside, window, below ... |
| `⌘ D S` | `devtools.inspect_at` | Opens DevTools for the active view and selects the element you click next ([below](#inspect-an-element)) |
| `⌘ D H` | `view.force_state.set` | Forces `:hover` on the element you click next in the active view ([below](#force-a-state)) |
| `⌘ D Q` | `view.force_state.reset` | Takes every forced state back, in every view |

`⌘` is the leader `Ctrl+Shift+Space` (see [Keyboard shortcuts](keyboard-shortcuts)).
`⌘ D W` also saves the new place as your `devtools.mode`.

The MCP tool `devtools_open` takes `target`, **one** view id (DevTools inspect one view, so
`"all"` is refused), and optionally `mode` (`docked-bottom`, `docked-right` or `window`) (see
[MCP server](mcp)).

## Inspect an element

> **Built for 0.8, not accepted on Windows yet.**

**Inspect element** in the [page's context menu](grid-and-views#the-pages-context-menu)
opens DevTools for that view - docked, as **DevTools mode** says - and selects the element under
the cursor in the Elements panel, highlighted in the view. `⌘ D S` (`devtools.inspect_at`) does
the same for the active view with the element you click next. DevTools in a **window** of their
own open but select nothing; dock them to get the selection.

The element selected is always **your page's**: rBrowser's own overlays under the pointer - the
rulers and guides, the design overlay's handle, the Peek tip, every plugin layer - are passed
over to the page's element beneath them, and on a scrolled page it is the element you clicked,
not one further up.

The MCP tool `devtools_inspect_at` takes `target` (one view; the active one when absent) and the
point `x`, `y` in CSS px of the page from the viewport's top-left corner, and answers the
element's `backendNodeId` and whether it was `selected` (false in a DevTools window). It passes
over rBrowser's overlays the same way.

## Force a state

A menu that opens on `:hover` closes as soon as the mouse leaves it - so you cannot drag a ruler
into it, pick a colour from it or take its screenshot. **Force state** keeps the state on -
`:hover`, `:active`, `:focus`, `:focus-visible`, `:focus-within`, `:visited` or `:target`:

1. Right-click the menu item (for a `li:hover > ul` menu, the `li`) in any view.
2. Choose **Force state › :hover** for this view, or **Force state › All views › :hover** for
   every view.

The element is found as **Inspect element** finds it: rBrowser's own overlays (a ruler, a
guide's handle, the peek tip) are passed over to your page's element. In the other views
rBrowser finds the same element with the selectors the click sync uses (a `data-testid`, the
role and name, the text, a CSS path); a view without it is named in the status bar, the others
are forced.

`:hover`, `:active` and `:focus-within` are given to every ancestor up to `<html>` too, as a
real hover does - otherwise `li:hover > ul` would not open. `:focus`, `:focus-visible`,
`:visited` and `:target` stay on the element.

The states stay while the mouse is elsewhere - rulers, the colour picker, screenshots - until you
choose the state again (it is checked while it is forced), **Force state › Reset states** (this
view) or **All views › Reset states**, or until the page navigates or reloads. While a state is
forced, the [activity bar](toolbar#activity-bar) has a **Forced states** entry: the states
and the views they are forced in (in a narrow window its icon and the number of views, the rest in
its tooltip), **Reset** for every view and the close button. The entry ends with the last forced
state. The status bar only carries the one-off messages: a view without the element, a failure,
the last state gone.

`⌘ D H` (`view.force_state.set`) forces `:hover` on the element you click next in the active
view; `⌘ D Q` (`view.force_state.reset`) takes every forced state back, in every view.

AI agents use the MCP tool `views_force_state`: `target` (`"all"`, a view id or a breakpoint),
the element as a point (`x`, `y` in CSS px of the page, in `view`) or a CSS `selector`,
`states` (default `["hover"]`, `[]` takes the element's back) and `clear: true` (without an
element: every forced state of the target).

**What it cannot do.** A menu that opens only through JavaScript (`mouseenter`, `mouseover`, a
"hover intent" timer) does not react to a forced `:hover`: there is no CSS state it reads. Open
it with a real hover then, and keep the mouse in it.

Force state works in Chromium views; Firefox and WebKit views are named in the status bar.
DevTools' own **:hov** pane and the [Overlays](overlays) plugin's *Forced state* overlay
force on their own; none of them takes back what another forced.

## rBrowser's own elements and contexts

**In the Elements panel.** rBrowser draws its overlays on the page - rulers and guides, the
design overlay, Peek, the check overlays, simulators, font marks, the colour picker - as
elements in the page. They all live in one element at the end of `<html>`:

```html
<rbrowser-layers aria-hidden="true">…</rbrowser-layers>
```

The Elements panel shows it as one collapsed line; it is not part of your site's code and is not
in your source files. Expand it only to look at rBrowser's own layers. It is there while a plugin
has a layer on the page (the rulers plugin keeps its hidden layer there while it runs) and goes
with the last one. It has no box of its own (`display: contents`), so it changes neither the
layout nor the stacking of your page. "Inspect element" passes over it to your page's element.

**Picking.** The element pick - `capture.element`, and **Inspect element** without a point -
never takes one of rBrowser's layers: a click on a ruler's handle or a guide picks nothing, and
the next click on the page is the pick.

The JSON and XML viewer is the one exception: it is the view of the document itself, not an
overlay, and stays a normal child of `<html>`.

**In the Console.** In docked DevTools the Console's JavaScript context picker lists only the
page's contexts - the top frame, its iframes and any extension's content scripts. rBrowser's own
isolated worlds (the sync agent's `rbrowser`, the core's `rbrowser-inspect`, `rbrowser-capture`
and the like, the plugins' `rbplugin-<id>`) are left out, so you cannot pick one by accident.
DevTools in their own window and outside CDP clients (Playwright, `chrome://inspect`) still see
every world.

## Which view is inspected

While DevTools are open, the toolbar's **DevTools** button is drawn pressed and its tooltip
names the inspected view and where DevTools are. Click it to close DevTools; the arrow beside it
opens the DevTools menu - inspect, dock, follow the active view, the framework DevTools
([Toolbar](toolbar#split-buttons)).

Docked DevTools **follow the active view**: click into another view and DevTools inspect that
one. Turn this off with **Settings › DevTools & Debugging › DevTools mode › Follow the active
view** (`devtools.followActiveView`); DevTools then stay with the view they were opened for.
DevTools in their own window always stay with their view.

## Docked DevTools: the whole dock, inspect mode, Lighthouse

Docked DevTools show **only the panels**: Chrome's screencast, a second copy of the page beside
them, is off, so Elements, Console, Network and the rest get the whole dock. The **element
inspector** then works in the view itself: the inspect button in DevTools, or `Ctrl+Shift+C`
with the focus in DevTools, highlights the element under the pointer in the real view, and a
click shows it in the Elements panel. The **Lighthouse panel** of DevTools runs its audit on
the inspected view like Chrome does.

Want the screencast anyway? **Settings › DevTools & Debugging › DevTools mode › Screencast in
DevTools** (`devtools.screencast`, off) shows it beside the panels; changing the setting closes
and reopens the dock, because the DevTools frontend reads it only when it starts. With the
screencast on, inspect mode picks in the screencast image, not in the view.

## Remembered size and place

rBrowser remembers the DevTools window's position and size in
`%LOCALAPPDATA%\rBrowser\devtools.json` and uses them the next time.

Drag the bar between the grid and docked DevTools to make the dock larger or smaller; the size is
kept as **Dock height** or **Dock width** (`devtools.dockHeight`, `devtools.dockWidth`), and the
grid keeps at least a quarter of the window.

## Emulation stays rBrowser's

DevTools' device toolbar can change a view's size, touch or user agent while you use it. When
DevTools close, rBrowser applies the view's own [emulation](emulation) again.

## Keys while DevTools have focus

With **Settings › Keyboard Shortcuts › Behaviour › Off while DevTools have focus**
(`shortcuts.disableInDevtools`, on by default), every key you type in DevTools goes to DevTools:
`Ctrl+Shift+C` (inspect element) and DevTools' other shortcuts work as in Chrome, and rBrowser's
leader does nothing there. Turn it off to use rBrowser's keys from inside DevTools too.

## Security

Docked DevTools are a web page of their own that talks to the inspected view over a WebSocket.
rBrowser keeps that connection private:

- The endpoint listens on `127.0.0.1` only, on a random port, and has no list of pages.
- Each connection needs a **one-time token** of 256 bits; it admits exactly one connection and is
  never written to a log.
- Only DevTools' own pages (origin `devtools://devtools`) may connect; a page from any other
  origin is refused.
- A connection is **pinned to the inspected page**: it reaches that page with its frames and
  workers, never another view or the browser as a whole. The Lighthouse panel's second session
  (`Target.attachToTarget`) is admitted for that page and the frames and workers it announced
  only; the other views, the shell and the browser target stay refused, and target discovery
  never lists them.
- DevTools' own pages are marked hidden, so outside CDP clients do not see them.
