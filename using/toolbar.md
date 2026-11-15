# Toolbar

The toolbar is the strip at the top of the window, above the grid. It never covers a view.
Messages appear in the [status bar](#status-bar) at the bottom of the window.
Every control runs a command, so each one also has a key (`⌘` is the leader
`Ctrl+Shift+Space`) and, where it makes sense, an MCP tool.

| Control | What it does | Keys | MCP tool |
| --- | --- | --- | --- |
| Back / Forward | Back or forward in **every** view | `⌘ V B` / `⌘ V F` | `back` / `forward` |
| Reload | Reloads every view; **Shift+click** bypasses the cache | `⌘ R R` | `reload` |
| Address bar | Type a URL and press Enter: every view opens it | `⌘ V A` focuses it, `⌘ V N` | `navigate` |
| Sync | Sync on or off for all views ([Sync](sync)); a notice beside it when Browsersync runs; **Desynced (n)** beside it while views cannot follow - a click resyncs them ([the desync button](sync#the-desync-button)) | `⌘ S S`, `⌘ S R` | `sync_set` |
| Layout preset | Picks a layout preset (shown only when the project has presets); beside it focus mode with previous/next and zoom to fit ([Layouts](layouts)) | `⌘ L L`, `⌘ L F`, `⌘ L Z` | `layout_set` |
| Add view | **+** beside the layout mode buttons: the hidden breakpoints, **Add all** and **New size…** ([Add and remove views](grid-and-views#add-and-remove-views)) | `⌘ V +`, `⌘ V *` | `view_add`, `view_add_size` |
| Breakpoint bar under every view | A switch after the layout controls, lit while the [breakpoint bar](grid-and-views#the-breakpoint-bar) is shown; its tooltip names the current shortcut | `⌘ O B` | `settings_set` on `ui.viewFooter.visible` |
| Environment | Switches between local, staging, live ... and keeps the path ([Environments](sessions-and-environments)) | `⌘ E E` | `environment_set` |
| Bookmarks | The project's bookmarks, grouped; **Bookmark this page** ([Bookmarks](bookmarks)) | `⌘ P B`, `⌘ P K` | `bookmarks_list`, `navigate`, `config_set` |
| Emulation | The **page colour scheme** (sun: light, moon: dark), reduced motion and reset for the active view; **Shift+click** applies to every view ([Emulation](emulation)). The sun and moon change only what the pages see as `prefers-color-scheme`, never rBrowser's own theme, and their tooltips say so | `⌘ V C`, `⌘ V M`, `⌘ V R` | `emulation_set` |
| Trust badge | Shown while the project is not trusted; opens the trust page ([Workspace trust](workspace-trust)) | `⌘ , T` | - |
| DevTools label | Names the view DevTools inspect while they are open ([DevTools](devtools)) | `⌘ D D` | `devtools_open` |
| Vue DevTools / React DevTools | Shown while the active view's page runs Vue or React; opens the framework's panel ([Vue and React DevTools](devtools-panels#vue-and-react-devtools)) | `⌘ D U`, `⌘ D A` | - |
| Recording | Shown while the recorder runs, with the number of steps; click to pause ([Recorder](recorder)) | `⌘ F P` | `recorder_stop` |
| Analyse breakpoints | Opens the breakpoint analyser's wizard ([Breakpoint analyser](breakpoint-analyzer)) | `⌘ B A` | `breakpoints_detect` |
| rBrowser theme | A menu for **rBrowser's own theme** - **System** (with what Windows uses now, *System (Windows: dark)*), **Light**, **Dark**, the one in effect marked *(current)* - for the toolbar, the panels, the settings and every window. Its icon is a sun and a moon in one in every state, with a small mark for the theme in effect (a screen, a sun with rays, a moon with stars); its name and tooltip say it in words, *rBrowser theme: System (Windows: dark)*. The pages keep their colour scheme ([below](#theme-or-page-colour-scheme)) | `⌘ V 0` steps through the three, `⌘ V =` back to System | `settings_set` on `ui.theme` |
| Settings | Opens the settings window ([Settings](settings-window)) | `⌘ , ,` | - |
| Plugin panels | Off by default. A switch at the right end: opens the [plugin panels](devtools-panels#dock-the-panels-in-the-window) - docked at their size, or their own window - and folds them back to the icon rail; lit while they are open, its icon shows the side they dock at, a dot while a panel a command opened waits in the rail | `⌘ P Z` | `panels_dock` |

The MCP tools are described in [MCP tools](mcp-tools).

**Breakpoint bar switch in the toolbar** (`ui.toolbar.footerToggle`, Settings › General ›
Appearance, on) removes only the button; the breakpoint bar is still switched in Settings › Layout
› Grid, from the view menu, the page's context menu and with `⌘ O B`.

**Theme switch in the toolbar** (`ui.toolbar.themeToggle`, Settings › General › Appearance, on)
removes only its button; the theme is still set in Settings and with `⌘ V 0`.

**Plugin panels switch in the toolbar** (`ui.toolbar.panelsToggle`, Settings › General ›
Appearance) is **off** by default: the panels open from their icon rail beside the views, from
the commands and with `⌘ P Z`. Switch it on to get the button back. A settings file that never
set the key follows the new default; one that saved *on* keeps the button.

## Theme or page colour scheme

Two controls look alike and do different things:

- **rBrowser theme** (the sun-and-moon menu at the right, near Settings, `ui.theme`) colours
  rBrowser itself: the toolbar, the status bar, the settings, the plugin panels, the canvas
  board, the label strips, the menus and the title bar. The pages in the views do not change.
- **Page colour scheme** (the plain sun and moon in the emulation group, named *Page colour
  scheme: light* and *Page colour scheme: dark* in their tooltips and in the More menu,
  `⌘ V C`) tells the pages in the active view - every view with **Shift+click** - to render light or dark, as
  `prefers-color-scheme`. rBrowser's own colours do not change.

## In a narrow window

> **Built for 0.8, not accepted on Windows yet.**

The toolbar never cuts a control off and the address bar never disappears. As the window gets
narrower:

1. The wide lists (layout preset, environment, bookmarks) shrink to an icon; the tooltip names
   what is chosen.
2. What still does not fit moves into the **More** menu at the right end, the least used first:
   the minimap, emulation, bookmarks, environments, … down to settings; the plugin panels switch
   goes last. Its entries are the same
   controls, so each does what its button does; the theme shows its three choices under its
   name.
3. The address bar keeps at least 240 px; below that the logo goes first.

`⌘ P T` (`ui.toolbar.overflow.open`) puts the focus on More; the first key (an arrow, Enter or
Space) opens the list, and nothing runs until you choose an entry. A **dot** on More means a
hidden control reports something - a recording that runs, sync paused for Browsersync, a
restricted workspace; the notice is the greyed line in the menu. An entry that opens a panel of
its own (the emulation extras) brings its group back into the toolbar while the panel is open,
or reads "(needs a wider window)" where there is no room for it.

**Toolbar in a narrow window** (`ui.toolbar.overflow`, Settings › General › Appearance): `menu`
(the default) as above, or `wrap` for a **second toolbar row** - the views move down by its
height, and only what two rows cannot hold goes into More. In a very narrow window the address
bar then takes the first row alone.

## Address bar

- Type `localhost:5173` or `example.com` - rBrowser adds the scheme: `http://` for local hosts
  (`localhost`, IP addresses, `*.test`, `*.local`, ...), `https://` for everything else. There is
  no search: text that is not an address is refused with a note.
- `javascript:`, `data:`, `blob:` and other schemes are refused; `http:`, `https:`, `file:` and
  `about:` pass.
- While you are not typing, the bar shows the address of the active view.

## The lists

- The **Layout preset** and **Environment** selects show the entry in effect as their first,
  greyed line - **No preset** or **No environment** while none is - and the entries below it.
  Choosing any entry applies it, the one shown, the first or the only one included; the select
  then shows the entry in effect again.
- The **Bookmarks** menu follows the project config at once: a bookmark you set, change or
  delete is in the list without a restart, from `config.local.json` too.

## Status bar

> **Built for 0.8, not accepted on Windows yet.**

Every message of rBrowser - an error, a warning, a notice, a success - appears in the **status
bar** at the bottom of the window, below the grid; it never covers a view. The toolbar shows no
message text: it is for controls only. Messages come from the address bar, the commands, the
plugins and checks, hot reload and the WSL helper, workspace trust and updates - for example a
request the core refused, a shortcut that could not be saved, or the hint that the built-in
Chromium is more than six weeks old (switch that hint off under **Settings › General ›
Updates**).

**On the left** the bar shows the latest message with its level as an icon **and** a word
(*Error*, *Warning*, *Info*, *Success*), its time and its text on one line across the window;
the tooltip holds the whole text when it is longer. A message about a setting has a link that
opens it in the settings window. The close button dismisses the message.

- **Errors and warnings stay** until you close them.
- **Info and success messages fade** after **Info stays for** (`ui.statusBar.infoTimeoutSec`,
  6 s; 0 keeps them until the next message), and a newer message replaces them at once.

**On the right** the history button counts the messages that arrived since you last looked.
Click it, or press `⌘ P L`, to open the **message history** in a popup above the bar: the last
messages, newest first, each wrapped in full, filtered by level (**All**, *Error*, *Warning*,
*Info*, *Success*), with **Copy** to put them on the clipboard as text. **Escape** closes it.

**The canvas zoom.** While the [canvas layout](layouts#canvas) is shown, the right of the
bar also holds the canvas zoom: the zoom of the active view's page in per cent (100 % shows its
page at its real size), minus and plus buttons, a slider from 0.5 to 200 %, and the number itself,
a button that opens the presets **Fit every view**, 25, 50, 75, 100, 150 and 200 % (the current
one ticked) as a menu **above** the bar, so it stays on the screen in fullscreen and at the
bottom edge of the screen; **Arrow up**, **Arrow down** or **F4** open it from the keyboard. **Canvas zoom in the
status bar** (`ui.statusBar.canvasZoom`, on) hides it.

A screen reader announces each new message: errors at once, everything else politely.

| Keys | Command | What it does |
| --- | --- | --- |
| `⌘ P S` | `status.toggle_bar` | Show or hide the status bar |
| `⌘ P L` | `status.history` | Open the message history |

Hidden, the bar gives its room to the grid, and messages still reach the history.

Under **Settings › Layout › Status bar** (user settings):

| Setting | Default | What it does |
| --- | --- | --- |
| **Show the status bar** (`ui.statusBar.visible`) | on | The bar at the bottom of the window |
| **Info stays for** (`ui.statusBar.infoTimeoutSec`) | 6 | Seconds an info or success message stays (0 to 600); 0 keeps it until the next one |
| **Messages kept** (`ui.statusBar.historySize`) | 200 | How many messages the history keeps (10 to 1000), oldest dropped first |
| **Canvas zoom in the status bar** (`ui.statusBar.canvasZoom`) | on | The canvas zoom at the right while the canvas layout is shown |

AI agents read the history with `status_messages` (`limit`, 1 to 1000, default 50; `level`):
the newest messages first, each with its level, text and the setting it is about. It is a read
only, and tokens in a message are masked.

## Keyboard

Every control is reachable with **Tab** and has a visible focus; dropdowns are native menus that
open over the views and leave nothing behind when they close. A switch that is on (pressed)
carries a ring as well as its colour.

**Tab goes round the window:** from the toolbar's last control into the active view, from the
page's last element into the status bar, and from there back to the toolbar; **Shift+Tab** goes
the other way. A part that is hidden is skipped. The plugin panels, the canvas board and the
settings and page windows are not in the ring - click into them or use their shortcut. The toolbar follows rBrowser's
theme (`ui.theme`, [above](#theme-or-page-colour-scheme)): the system's light or dark mode by
default, or the one chosen in the theme menu or under **Settings › General › Appearance**.

**Contrast and motion.** Text and controls meet WCAG AA contrast in both themes - the light theme
uses darker shades of its colours - in the shell and in the plugin panels alike. When Windows
has **Animation effects** off (*Settings › Accessibility › Visual effects*), rBrowser's own
transitions and animations are off too; the pages in the views follow their own
`prefers-reduced-motion` ([Emulation](emulation)).

The full list of keys is [Keyboard shortcuts: every command](keyboard-shortcuts).
