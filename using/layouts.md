# Layouts

A project opens on the **[canvas](#canvas)**, rBrowser's built-in layout mode: it places the views
itself until you move one. The [grid](grid-and-views) comes from the project's `layout`.
**Layout presets** keep further grids at hand - all breakpoints, only the phones, one large view -
and **focus mode** shows a single view with a quick switcher. The
**[layout modes](#layout-modes)** put the views in one row, in two parts or freely on the canvas.

## Layout presets

Name the presets in `.rbrowser/config.json` (**Settings › Layout › Layout presets**, `layouts`):

```json
"layouts": {
  "default": "overview",
  "presets": {
    "overview": { "mode": "grid" },
    "phones": { "layout": { "columns": 2, "rows": 1, "cells": [
      { "breakpoint": "iphone", "col": 1, "row": 1 },
      { "breakpoint": "pixel",  "col": 2, "row": 1 } ] } },
    "desktop": { "mode": "focus", "focus": "desktop" }
  }
}
```

- `presets` are named; their order in the file is the order of the keys `⌘ L 1` to `⌘ L 9`.
- Each preset has a `mode`: `canvas`, `grid`, `focus`, or one of the
  [layout modes](#layout-modes) `horizontal` and `split`. A preset without `mode` is a canvas
  preset - unless it has a grid of its own (`layout`, as `phones` above), which makes it a grid
  preset. A config that names a mode keeps it, and rBrowser writes the `mode` of every preset it
  saves.
- `layout` is the preset's grid, written like the top-level `layout`; without it the preset uses
  the top-level `layout`.
- `focus` names the breakpoint a focus preset shows first; without it, the first breakpoint.
- `default` is the preset rBrowser starts with. Without it - a new project from `rbrowser init`,
  a folder without a config - the project opens in the canvas over the views of the top-level
  `layout`. To start in a grid, make a grid preset the default (`"default": "overview"` above).
  Switching the mode of the top-level layout with `⌘ L G` and the other mode keys lasts for the
  session.
- `hidden` lists the breakpoints whose views the preset leaves closed; choosing it restores that
  selection, `[]` opens every view, and a preset without `hidden` leaves the selection as it is
  ([Add and remove views](grid-and-views#add-and-remove-views)).

Switching a preset **rebuilds the grid without a restart**. Views whose cell keeps its
breakpoint keep their page; a view that is new opens the page the grid showed.

## Focus mode

Focus mode shows **one view** of one breakpoint in place of the grid. It starts with the active
view's breakpoint (or a focus preset's `focus`) and needs at least one Chromium breakpoint.
Leaving it returns to the layout and the mode you came from - a split stays a split, a canvas a
canvas - or to the top-level `layout` after a focus preset. The switcher steps through the
Chromium breakpoints and wraps around at the end.

In focus mode the toolbar shows the quick switcher: *previous breakpoint*, **Showing *name***,
*next breakpoint*. While the toolbar has the keyboard focus, **Left** and **Right arrow** do the
same; they never reach the page, and they leave the address bar and the selects alone. Turn the
arrows off with **Settings › Layout › Focus mode › Arrow keys switch breakpoints**
(`focusMode.arrowKeys`).

Each arrow key opens the next breakpoint's view and loads the page in it. With **Keep the
keyboard focus on arrow keys** (`focusMode.keepFocus`, on) the loading page leaves the keyboard
focus where it is, so one click into the toolbar is enough to step through every breakpoint;
a click into a view still gives the view the focus. Off, the new view takes the focus as a page
does after a navigation, and you click into the toolbar again before the next arrow key. Without
a click into the toolbar, `⌘ L ]` and `⌘ L [` step from anywhere.

## Toolbar and keys

The toolbar's layout group holds the **Layout preset** pulldown (a native menu below its button,
[Toolbar](toolbar#the-pulldowns)), the **Focus mode** button (a single window), the quick
switcher in focus mode and **Zoom the grid to fit** (four corners pointing out). The preset
pulldown appears only when the project has presets; without any, the toolbar leaves it out.

| Keys | Command | What it does |
| --- | --- | --- |
| `⌘ L 1` ... `⌘ L 9` | `layout.preset.1` ... `9` | The first to ninth preset of the config |
| `⌘ L L` | `layout.select_preset` | The next preset in config order |
| `⌘ L F` | `layout.focus_mode` | Focus mode on or off |
| `⌘ L ]` / `⌘ L [` | `layout.focus_next` / `layout.focus_prev` | Next or previous breakpoint in focus mode |
| `⌘ L Z` | `layout.zoom_to_fit` | Zoom to fit: every view in sight - every cell zoomed to fit, zoom set by hand undone; on the canvas the camera fits every view |

`⌘` is the leader `Ctrl+Shift+Space` (see [Keyboard shortcuts](keyboard-shortcuts)).
The preset and focus commands are covered by the MCP tool `layout_set`. Zoom to fit is also in
the main menu (≡ › Layout › Zoom to fit); on the canvas the MCP tool `canvas_zoom` with
`level: "fit"` runs it.

## Zoom

Three zooms, each for its own job:

- **Zoom to fit** (`⌘ L Z`, ≡ › Layout › Zoom to fit, **Fit every view** in the canvas zoom's
  presets): every view in sight - in the grid every cell zoomed to fit the window, on the canvas
  the camera fits every view.
- **View scale** (≡ › View › View scale ›, `⌘ V I` / `⌘ V O` / `⌘ V Z`): draws the active view
  larger or smaller in its cell, or every view back to its cell; the page's width - and so its
  breakpoint - stays ([Grid and views](grid-and-views#zoom)).
- **Page zoom** (≡ › View › Page zoom ›): the page's own zoom, which changes its CSS width
  ([Page zoom in a view](grid-and-views#page-zoom-in-a-view)).

Under **Settings › Layout › Zoom**:

| Setting | Key | What it does |
| --- | --- | --- |
| **Zoom to fit** (on) | `grid.fitToWindow` | After a preset or focus-mode change, every view goes back to fitting its cell; zoom you set by hand is undone |
| **Default cell zoom** (`fit`) | `grid.defaultZoom` | The zoom of the cells rBrowser lays out itself - a layout without `cells`, the focus-mode view: `"fit"` or a factor from `0.25` to `1` |

Cells written in the config keep their own `zoom`. The zoom keys of a single view (`⌘ V I`,
`⌘ V O`, `⌘ V Z`) are on [Grid and views](grid-and-views).

## Layout modes

Besides the grid and focus mode, a preset can lay the views out in three more ways. Switching
modes **never reloads a page**: the views stay the same browsers, only their place and size
change, so the state of your page survives.

| Keys | Command | Mode |
| --- | --- | --- |
| `⌘ L G` | `layout.mode.grid` | Back to the grid of the current preset |
| `⌘ L H` | `layout.mode.horizontal` | **Horizontal**: all views in one row, the same height, scrolled sideways |
| `⌘ L S` | `layout.mode.split` | **Split**: one side large, the other views stacked beside it |
| `⌘ L C` | `layout.mode.canvas` | **Canvas**: every view where you put it |

The toolbar's layout group has the same four as buttons, followed by the controls of the mode
you are in.

[Removing a view](grid-and-views#add-and-remove-views) works in every mode: a grid with
explicit cells keeps the empty slot (`hidden: <label>`), a computed grid, the row and the split
flow anew, the canvas keeps the places of the views that stay, and focus mode skips the hidden
breakpoints. Adding one puts it back where the mode would place it - on the canvas at the point
you right-clicked.

### Horizontal

All views stand in one row at the same height - the grid area's (`fit`) or a height you choose -
and the row scrolls sideways. `⌘ L ]` and `⌘ L [` move it one view on or back, and `⌘ L .`
scrolls to the active view. Views out of sight are throttled, like views without room in the
grid.

### Split

A **divider** splits the area: the **primary** breakpoints on one side, the **secondary** ones
stacked on the other. The divider is a **slider in the toolbar** (mouse or arrow keys) - the gap
between the views cannot take the mouse. From anywhere:

| Keys | Command | What it does |
| --- | --- | --- |
| `⌘ L Right` / `⌘ L Left` | `layout.split.grow` / `layout.split.shrink` | Moves the divider by **Divider keyboard step** |
| `⌘ L W` | `layout.split.swap` | Swaps the sides |

Moving the divider moves the views; nothing is rebuilt or reloaded. The ratio is saved when you
let go of the slider and with each arrow key step on it (see
[Where the modes keep their fields](#where-the-modes-keep-their-fields)). Without `primary` the
active view's breakpoint is the large side; without `secondary` every other breakpoint is on the
other.

### Canvas

Every view sits at its own place, with its own zoom, on a canvas larger than the window. Until you
move them - in a new project, say - the canvas lays the views out itself, every view in sight. A
moved view **snaps** to the snap grid (8 DIP by default) and to the edges of nearby views.
Positions are saved when you let go (see [Where the modes keep their fields](#where-the-modes-keep-their-fields)).

In the canvas, each view's **label** sits on a board behind the views, and the board takes the
mouse:

- **Drag a label** to move its view. The view follows live; on release it snaps and its place is
  saved. It never goes past the edge of the canvas. **Escape** during the drag puts it back.
- **Drag the empty canvas** to pan it. The canvas keeps where you let go; **Escape** during the
  drag returns it.
- **Hold Space and drag** anywhere on the board - a label too - to pan instead of moving a view
  (**Pan with Space + drag**, `layoutModes.spacePan`, on). Over the pages themselves Space stays
  the page's key, so a space typed into a field is a space.
- **Hold the middle mouse button and drag** to pan the same way, anywhere on the canvas - over
  a view, a label or a breakpoint bar too (**Pan with the middle mouse button**,
  `layoutModes.middleButtonPan`, on). **Escape** puts the canvas back. A middle click without
  dragging still reaches the page, so a link opens in the background as usual.
- **Ctrl + mouse wheel** over the free canvas, a label or a breakpoint bar zooms the canvas around the
  pointer, and the views are scaled with it (**Zoom the canvas with Ctrl + wheel**,
  `layoutModes.wheelZoom`, on). Over a view the wheel zooms that page
  ([page zoom](grid-and-views#page-zoom-in-a-view)). rBrowser's own toolbar
  never zooms.
- **Ctrl+0** with the keyboard focus on the board sets the canvas to 100 %. In a view, the shell
  and DevTools `Ctrl+0` stays the page's zoom reset.
- **Click a label** to make its view the active view. A label also takes the keyboard focus
  (**Tab**): the **arrow keys** move its view one step of the snap grid (1 DIP with no grid), and
  **Enter** or **Space** makes it the active view (Space held for a pan does not).
- **Right-click a label** for the view menu - Remove view, Set as active, Size…, Engine, Pop out,
  Center on this view - and **right-click the empty canvas** to add a hidden breakpoint at that
  point, Add all, New size…, Zoom to fit or Center here
  ([Add and remove views](grid-and-views#add-and-remove-views)).
- The labels read as in the other modes: the breakpoint's name, then its size and pixel ratio,
  `Mobile  393 × 852 @3x` (no `@` at a ratio of 1). **Click the active view's label** to open
  the same size quick pick as in the grid - the project's breakpoints, the device presets, a free
  size ([Grid and views](grid-and-views#change-the-size-of-a-view)). The first click on
  an inactive view's label makes it active, the next one opens the pick; a drag moves the view
  and opens nothing.

**Views and frames move together.** While you drag a label or pan the canvas, each view, its
label, frame and footer frame move as one: the board draws the frames the core sends for each
move, and the core moves the views once the board has painted them, as for a zoom - one move at a
time, the newest one. To look into a drag that lags on your machine, set **Log level**
(`logs.level`, Settings › Advanced) to `debug`, drag, and save the
[diagnostics ZIP](about#save-diagnostics): the log target `rbrowser::canvas_pace` records each step with its
time.

**Zoom up to 200 %.** The canvas zoom is counted as the zoom of the **active view's page**: 100 %
shows its page at its real size, whatever zoom the view has on the canvas. It goes up to the point
where the largest view shows its page at 200 %. Zooming to a level keeps the
active view in the middle of the area. While the canvas is shown, the
[status bar](toolbar#status-bar) shows the level with a slider, minus and plus and the
presets (**Fit every view**, 25 to 200 %) in a menu that opens above the bar; **Canvas zoom in the status bar**
(`ui.statusBar.canvasZoom`, on) hides it.

The leader `Ctrl+Shift+Space` works with the focus on the board as anywhere else. One thing the
labels of the grid do is not on the board yet: the short name-and-size note after a breakpoint
shortcut.

The **minimap** in the toolbar shows every view and the part of the canvas you see:

- **click** a point to centre the canvas there;
- **drag** a view to move it there;
- the **arrow keys** pan by a quarter of the visible area, **Enter** centres on the active view.

| Keys | Command | What it does |
| --- | --- | --- |
| `⌘ L P` | `layout.canvas.place` | Brings the active view into the middle of what you see |
| `⌘ L .` | `layout.center` | Centres the canvas on the active view |
| `⌘ L M` | `layout.minimap.toggle` | Minimap on or off |
| `⌘ L Z` | `layout.zoom_to_fit` | Zoom so that every view is in sight |
| `⌘ L 0` (on the board also `Ctrl+0`) | `canvas.zoom.reset` | The active view's page at 100 % |
| `⌘ L Plus` / `⌘ L -` | `canvas.zoom.in` / `canvas.zoom.out` | One step in or out: 1, 2.5, 5, 10, 25, 50, 75, 100, 125, 150, 200 % |

A view that reaches past the window's edge shows the part of its page inside, cut at the edge; a
view cut at the top keeps its label at the top edge, so you can still drag it, and a view panned
into the window runs at once. Only a view wholly outside is paused. Changing a view's size - by
the quick pick, Size…, `Ctrl+Shift+1…9`, a device or MCP - redraws it at once.

Panning by keyboard alone goes through `⌘ L .`, the minimap or MCP; there is no chord for a
drag.

### In the config

```json
"layouts": {
  "presets": {
    "row":   { "mode": "horizontal", "height": "fit", "gap": 8 },
    "sides": { "mode": "split", "orientation": "vertical", "ratio": 0.6,
               "primary": ["desktop"], "secondary": ["tablet", "mobile"] },
    "board": { "mode": "canvas", "snap": 8, "items": [
      { "breakpoint": "desktop", "x": 0,    "y": 0, "zoom": 0.5 },
      { "breakpoint": "mobile",  "x": 1000, "y": 0, "zoom": 1 } ] }
  }
}
```

| Field | Mode | What it is |
| --- | --- | --- |
| `height` | horizontal | `"fit"` or a height in DIP; **Horizontal row height** when absent |
| `gap` | horizontal | The gap between the views in DIP; the grid's `gap` when absent |
| `orientation` | split | `vertical` (primary left) or `horizontal` (primary on top) |
| `ratio` | split | The primary side's share, 0.1 to 0.9 |
| `primary`, `secondary` | split | The breakpoints of each side |
| `snap` | canvas | The snap grid in DIP, 0 for none; **Canvas snap grid** when absent |
| `items` | canvas | Where each view sits (`breakpoint`, `x`, `y`, `zoom`); a breakpoint without an item is placed after the others |

### Where the modes keep their fields

A mode button or key does not need a preset. When the current preset has that mode, the divider,
the canvas positions and the row's height go into **that preset**. Otherwise - over the top-level
`layout`, or over a preset of another mode - they go into the top-level layout's **`layout.modes`**,
one entry per mode with the fields above:

```json
"layout": {
  "columns": 3, "rows": 1,
  "modes": {
    "split":  { "ratio": 0.6, "primary": ["desktop"] },
    "canvas": { "snap": 8, "items": [
      { "breakpoint": "desktop", "x": 0, "y": 0, "zoom": 0.5 } ] }
  }
}
```

rBrowser writes `layout.modes` into the file that already has it - `.rbrowser/config.json` - and
otherwise into your own `.rbrowser/config.local.json`, so your positions stay yours until you move
them into the project file. The current preset stays current. `modes` in a preset's own `layout`
is ignored.

Earlier builds created presets named **`split`** and **`canvas`** for this, which then showed up in
the preset pulldown beside the mode buttons. rBrowser leaves them alone; if you did not make them
yourself, delete them from `layouts.presets` - usually in `.rbrowser/config.local.json`.

### Save the arrangement as a preset

Once the views sit where you want them - placed on the canvas, the split's divider moved, a grid
you like - **save the layout as a preset**: the save button beside the layout mode buttons, `⌘ L N`
(`layout.save_preset`) or the command palette. A bar over the toolbar asks for the **name**
(prefilled with the selected preset, else the mode; 1 to 40 letters, digits, spaces, `.`, `-` or
`_`) and, with a switch, whether to **share it with the team**: on, it goes into
`.rbrowser/config.json`; off, into your own `.rbrowser/config.local.json` - it starts as **Save
layout presets to** says. **Enter** saves, **Escape** closes. The new preset is selected at once
and appears in the layout preset pulldown and under `⌘ L 1…9`.

The preset keeps the mode with what it needs: on the canvas every view's place and zoom (the ones
you never moved too - not the part of the canvas you are looking at), the split's ratio and sides,
the row's height, the grid in effect, or focus mode's breakpoint - and which views are open
(`hidden`). A preset of the same name in the same file is replaced. Which file the bar starts with is the setting **Save layout presets to**
below.

### Settings

Under **Settings › Layout › Further modes** (user; [reference](settings#further-modes)):

| Setting | Default | What it does |
| --- | --- | --- |
| **Canvas snap grid** (`layoutModes.snap`) | 8 | The snap grid in DIP (0 for none), when the preset sets none |
| **Canvas minimap** (`layoutModes.minimap`) | on | The minimap in the toolbar |
| **Minimap position** (`layoutModes.minimapPosition`) | `end` | At the end or the start of the toolbar |
| **Horizontal row height** (`layoutModes.horizontalHeight`) | `fit` | When the preset sets none |
| **Divider keyboard step** (`layoutModes.splitStep`) | 0.05 | One key step of the divider, as a share of the area |
| **Pan with Space + drag** (`layoutModes.spacePan`) | on | Space held turns any drag on the canvas, a label's too, into panning; a drag on the empty canvas always pans |
| **Show views cut at the edge** (`layoutModes.showPartialViews`) | on | A view reaching past the window's edge shows the part inside; off hides it as soon as part of it leaves |
| **Pan with the middle mouse button** (`layoutModes.middleButtonPan`) | on | The middle button held and dragged pans the canvas, over a view too; a click without dragging reaches the page |
| **Zoom the canvas with Ctrl + wheel** (`layoutModes.wheelZoom`) | on | Ctrl + wheel over the canvas, a label or a breakpoint bar zooms it around the pointer; off, the wheel does nothing there |
| **Save layout presets to** (`layoutModes.savePresetTo`) | `local` | Where "Save layout as preset" writes when it is not told: `local` (`config.local.json`) or `project` (`config.json`, shared) |

### For AI agents

`layout_set` takes `mode` (`grid`, `focus`, `horizontal`, `split`, `canvas`) with the mode's
fields - `height`, `gap`; `orientation`, `ratio`, `primary`, `secondary`; `snap` - and saves them
like the toolbar does: into the current preset when it has that mode, else into `layout.modes`
(its answer's `persisted` names the preset, or `"layout"`). `canvas_place` moves one view on the canvas: `target` (a view or
breakpoint id, the active view when absent), `x`, `y` in DIP and optionally `zoom` (0.1 to 1); it
answers the snapped place. `canvas_zoom` zooms the canvas: `level` is the active view's page
zoom (`1` = 100 %, at most `2`) or `"fit"`, 100 % when absent; the steps in and out have no
tool. `layout_save_preset` saves the layout shown as a preset and selects it:
`id` (the name) and optionally `file` (`local` or `project`; the setting above when absent); it
answers `{ id, file, mode }`. See [MCP tools](mcp-tools).

See also [Settings](settings) and [Configuration](configuration).
