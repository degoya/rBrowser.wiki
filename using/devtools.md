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

The MCP tool `devtools_inspect_at` takes `target` (one view; the active one when absent) and the
point `x`, `y` in CSS px of the page from the viewport's top-left corner, and answers the
element's `backendNodeId` and whether it was `selected` (false in a DevTools window).

## Which view is inspected

While DevTools are open, the toolbar shows a button **DevTools: *view*** that names the
inspected view; its tooltip also says where DevTools are. Click it to close DevTools.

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
