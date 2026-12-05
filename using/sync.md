# Sync

With sync on, what you do in one view happens in every view: navigating, scrolling, clicking,
typing, pressing keys, choosing in forms and hovering. rBrowser replays it as **real input** - the
same mouse and keyboard events a person would cause - so `:hover` styles, focus and default
actions work as they should, and the page sees `isTrusted` events. Firefox and WebKit windows
take part too (see [Engines](engines)).

The view you work in is the **active view**; it leads, the others follow. Until you choose one,
the first view of the grid leads. A click on a view's label strip makes it the active view, the
leader. With **A click into a view makes it active**
(`sync.activateOnFocus`, off by default) a click into the page does the same. The clicks and keys
sync replays in the other views never take the lead.

## How a click gets from one view to the others

1. You click in the active view. A small script in that view, the **sync agent**, notes the
   element and where on it you clicked - not the screen position, so the click lands on the same
   spot of the same button at another width.
2. In every other view, the agent finds that element again. A responsive page often has two
   copies of one link, a desktop and a mobile one; the agent takes the one that is visible at
   that view's width.
3. rBrowser sends the click there as real input, scaled to the view's zoom and pixel ratio. A
   touch view gets a tap (`pointerType == "touch"`).
4. A view where the element does not exist or is hidden shows **desynced** (below).

The agent finds an element by its `data-testid`, else by its role and accessible name (a button
labelled "Save"), else by a stable id, its text or its place in the page. Class names that
build tools generate (`css-1x2y3z`, CSS-module hashes, styled-components) are never used, so a
rebuild of your CSS does not break sync. Open shadow DOM is followed.

A click into a dropdown that opens only on hover - in a `nav`, a `header`, a `navigation`,
`menubar` or `menu` role, or under an entry with `aria-haspopup` - first hovers its menu entry in
the other views, so the dropdown opens there too. This needs **Sync clicks** and **Sync hover**.

Text is replayed as text, not as key codes, so what you type with AltGr on a German keyboard
(`@`, `€`) arrives as typed. Enter, Tab, arrows and shortcuts arrive as keys.

## What your page sees

Nothing of the agent. It runs in an **isolated world**, a JavaScript context of its own beside
the page's: the page cannot see it, cannot disturb it, and its Content Security Policy does not
apply to it. The agent changes nothing in the DOM and only listens; events your own scripts
dispatch are not recorded, because the page runs them in every view anyway. Replayed input is
marked, so it is never sent back (no echo).

**Passwords.** Keys and text typed into a password field still reach the other views (they need
them to log in too), but they are masked in every log; MCP and the recorder never see them in
clear.

If your page wants to know it runs in rBrowser, or talk to its copies in the other views, see
[Page API and message bus](page-api).

## Navigation

Navigation follows in two ways. A click on a link is replayed like any click, so every view
follows its own link - the mobile menu's link in the mobile view. If a view has not reached the
active view's page after the **settle time** (`sync.navigationSettleMs`, 1 s), it loads the
active view's address: a link that leads to `/m/product` on mobile and to `/product` on desktop
still ends with every view on the active view's page.

- A route change in a single-page app (Vue Router, React Router) follows through the history API,
  without a reload, so the app keeps its state.
- Typing an address in the toolbar, **Back** and **Forward** act on every view.
- A change of the fragment (`#section`) only counts as navigation with
  **Follow hash changes** (`sync.navigationIncludeHash`, off).

### A view on its own page

`⌘ S U` (**Navigation sync on/off for the active view**) decouples the active view's navigation:
it stays on its page while the others move on, and its label strip shows its address while it
differs from the active view's (**Address in the label strip**, `ui.cellLabel.address`, Layout ›
Grid). In the config, `"syncNavigation": false` on a breakpoint does the same from the start.
Clicks, typing and scrolling still sync where the element exists. `⌘ S U` again couples it back.

**An address of its own.** A click on the address in a decoupled view's label strip - or
`⌘ S L` (`view.edit_address`), the palette, or the page menu's **Sync › Edit this view's
address** - opens an address field in the strip, never over a view (on the canvas, in the
board's label). **Enter** opens the address in that view only; the other views keep their pages.
**Escape**, or a click elsewhere, closes it. It takes what the toolbar's address bar takes:
`http`, `https` and `file` addresses, and a path, opened under the environment in effect. Any
other address - `javascript:`, `data:`, `chrome:` and the like - is refused, and the status bar
names the reason. A view that follows the active view has no field: the menu entry is disabled
and says so. **Address field for a decoupled view** (`ui.cellLabel.addressEditable`, Layout ›
Grid, on) switches it off. AI agents open a page in one view with MCP
`navigate { target: <view id>, url }`.

### Browsersync

A page served by Browsersync with ghost mode syncs clicks, scrolling and forms by itself; with
rBrowser's sync on too, every input would happen twice. rBrowser notices the Browsersync client,
switches its own sync off and says so in a notice. **Sync anyway** switches it on again and keeps
it on for that site. **Pause sync for Browsersync** (`sync.detectBrowsersync`) turns the check
off.

## Scrolling

rBrowser does not copy the scroll position in pixels - the same pixel offset shows different
content at different widths. It finds the element at the top of the active view (under a fixed
header, if the page has one) and brings **the same element to the top** of every other view.
The very top and the very bottom of a page are always exact; a view that cannot find the element
falls back to the same percentage of its height and is **not** marked as desynced for it.

- Scrolling inside a container - a sidebar, a modal, a wide table scrolled sideways - scrolls the
  same container in the other views; the page stays where it is.
- Pages that take over scrolling themselves (scroll-jacking, smooth-scroll libraries) follow
  better with **Scroll sync mode** `wheel` (`sync.scrollMode`), which replays the mouse wheel
  instead.
- A view that falls behind during fast scrolling jumps to the last position waiting for it, and
  only the `wheel` mode listens for the wheel at all.
- `⌘ S C` switches scroll sync on and off.

## Forms

A choice in a select (also `multiple`), radio button, checkbox, slider, colour or date field
reaches the other views as **the same state**, and the page's own `input` and `change` handlers
fire there too, so React and Vue forms update. Clicking a checkbox's label toggles it exactly once
in every view. No native picker opens in the other views.

- **File inputs are never synced**; the other fields go on syncing.
- **Focus sync** (`sync.focus`, off; `⌘ S F`) gives the same field the focus in every view,
  without scrolling them.

### Submit only once

A form is sent **once**, from the view where you filled it. The other views do not submit; they
follow to the result page when the active view gets there. A sign-up form therefore creates one
account, not one per breakpoint. **Submit only in the active view** (`sync.leaderOnlySubmit`) turns
this off, so every view sends its own submit.

With [sessions](sessions-and-environments#sessions), every session has a leader of its own
(`sync.leaderPerSession`, on): a view logged in as `admin` submits its own form, once for that
session.

A page's own scripts are another matter: a `fetch` or XHR request that a script sends on a click
runs in every view, because the click is replayed in every view. Keep that in mind on pages that
write data on a plain click.

## The desync button

A view that cannot follow (the element is missing at that width, hidden, or the replay timed
out) is **desynced**; the other views carry on. A view counts as desynced when it has not
replayed a click, input or key within **Desync timeout** (`sync.desyncTimeoutMs`, 750 ms).

While any view is desynced, the toolbar's sync group shows a **Desynced (n)** button, *n* the
number of such views; its tooltip names them. Click it, or press `⌘ S R` (**Resync the desynced
views**), and every desynced view loads the active view's address; the button goes with the
last one, and the keyboard focus moves to the sync switch.
The [activity bar](toolbar#activity-bar) has an entry for them as well, with the views
by name and **Resync**.

## Switching sync off

| Keys | Command | What it does |
| --- | --- | --- |
| `⌘ S S` | `sync.toggle` | Sync on or off as a whole |
| `⌘ S X` | `sync.toggle_view` | The active view out of sync, or back in |
| `⌘ S N` | `sync.skip_next` | The next click happens only in the active view (opening a burger menu in one view); the click after it syncs again |
| `⌘ S U` | `sync.toggle_view_navigation` | The active view's navigation on its own (above) |
| `⌘ S C` | `sync.toggle_scroll` | Scroll sync on or off |
| `⌘ S F` | `sync.toggle_focus` | Focus sync on or off |
| `⌘ S R` | `sync.resync` | Bring every desynced view back |

**Don't sync the next click** is also in the page's right-click menu. Right clicks themselves are
not replayed unless **Sync right clicks** (`sync.contextMenu`) is on, because the browser's own
menu would open in every view.

An AI agent switches the same with the MCP tool `sync_set`, and replays input with `click`,
`type`, `hover`, `press_key` and `scroll` (see [MCP tools](mcp-tools)).

## Settings

Under **Settings › Sync**, per project (also in `config.json` or `config.local.json`):

| Setting | Default | What it does |
| --- | --- | --- |
| **Sync navigation** (`sync.navigation`) | on | Navigating in one view navigates the others |
| **Navigation settle time** (`sync.navigationSettleMs`) | 1000 ms | How long a synced click has before the views load the active view's address |
| **Follow hash changes** (`sync.navigationIncludeHash`) | off | A different `#fragment` counts as another page |
| **Pause sync for Browsersync** (`sync.detectBrowsersync`) | on | See above |
| **Sync scrolling** (`sync.scroll`) | on | Scrolling, also inside scroll containers |
| **Scroll sync mode** (`sync.scrollMode`) | `anchor` | `anchor` brings the same content to the top; `wheel` replays the wheel |
| **Scroll end delay** (`sync.scrollDebounceMs`) | 150 ms | When the end position is sent once more after scrolling stops |
| **Sync clicks** (`sync.click`) | on | Clicks, double clicks, press and release |
| **Sync text input** (`sync.input`) | on | Typed text |
| **Sync keyboard** (`sync.keyboard`) | on | Key presses |
| **Sync hover** (`sync.hover`) | on | Moving the pointer onto another element (not for touch) |
| **Hover throttle** (`sync.hoverThrottleMs`) | 100 ms | The least time between two hover moves; raise it if hover menus flicker |
| **Desync timeout** (`sync.desyncTimeoutMs`) | 750 ms | When a view that has not replayed an event counts as desynced |
| **Sync right clicks** (`sync.contextMenu`) | off | Replays right clicks |
| **Sync form controls** (`sync.forms`) | on | Selects, radios, checkboxes and other controls |
| **Sync focus** (`sync.focus`) | off | The focused field in every view |
| **Submit only in the active view** (`sync.leaderOnlySubmit`) | on | A form is sent once |
| **One leader per session** (`sync.leaderPerSession`) | on | One submit per session |

A switch that is off stops the agent from recording that kind of input at all. The full list
with allowed values is [Settings reference › Sync](settings#sync).

## Limits

- File inputs, closed shadow DOM and what is drawn on a `<canvas>` cannot be synced (a canvas app
  can sync itself over the [message bus](page-api)).
- Drags, long presses and input method editors (IME) are not replayed yet; nor is input inside
  iframes.
- A page's own non-GET requests on a click run in every view (above).
