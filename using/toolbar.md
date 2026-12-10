# Toolbar

The toolbar is the strip at the top of the window, above the grid. It never covers a view.
The window's title names the project, rBrowser's version and the credit line
([The version in the title bar](about#the-version-in-the-title-bar)).
Messages appear in the [status bar](#status-bar) at the bottom of the window; the error of an
action you started shows [at the top](#errors-at-the-top) as well.
Every control runs a command, so each one also has a key (`⌘` is the leader
`Ctrl+Shift+Space`) and, where it makes sense, an MCP tool.

From left to right: the logo, back / forward / reload, the address bar, **DevTools**, **Sync**,
**Screenshot** and **Video**, the Browsersync and framework notices, **Portal**, **Layout**,
**Environment**, **Bookmarks**, **Emulation**, the trust badge, the recorder and sitemap notices,
the canvas minimap, **Checks**, **Settings**, the plugin panels switch and the
[main menu ≡](#the-main-menu).

| Control | What it does | Keys | MCP tool |
| --- | --- | --- | --- |
| Back / Forward | Back or forward in **every** view | `⌘ V B` / `⌘ V F` | `back` / `forward` |
| Reload | Reloads every view; **Shift+click** bypasses the cache | `⌘ R R` | `reload` |
| Address bar | Type a URL and press Enter: every view opens it | `⌘ V A` focuses it, `⌘ V N` | `navigate` |
| DevTools | A [split button](#split-buttons): opens or closes DevTools for the active view, drawn pressed while they are open; the tooltip names the view and where they are ([DevTools](devtools)) | `⌘ D D` | `devtools_open` |
| Sync | Sync on or off for all views ([Sync](sync)); a notice beside it when Browsersync runs; **Desynced (n)** beside it while views cannot follow - a click resyncs them ([the desync button](sync#the-desync-button)) | `⌘ S S`, `⌘ S R` | `sync_set` |
| Screenshot | A [split button](#split-buttons): a screenshot of the active view ([Screenshots](screenshots)) | `⌘ C S` | `screenshot` |
| Video | A [split button](#split-buttons): starts or stops a video of the active view ([Video recording](video)) | `⌘ C V` | `record_video` |
| Vue DevTools / React DevTools | Shown while the active view's page runs Vue or React; opens the framework's panel ([Vue and React DevTools](devtools-panels#vue-and-react-devtools)) | `⌘ D U`, `⌘ D A` | - |
| Portal | A phone-and-tablet button for the [portal](portal). **Off**: a click starts the portal and shows a QR code to pair a device - only when **Settings › Security & Privacy › Portal and pairing › Portal** allows it; otherwise the status bar says where to allow it. **On**: the button is tinted, the number of paired devices stands on it, and a click opens a menu: **Show QR code to pair**, **Devices** (the Portal panel), then under the heading **Disconnect a device** one row per paired device (**All devices** from two on), and **Stop portal**. Its name and tooltip say the state - *Portal: off*, *Portal: on, no device paired*, *Portal: on, 2 devices paired* - and the tooltip names the shortcut | `⌘ S P`, `⌘ S Q`, `⌘ P D`, `⌘ S D` | `portal_devices`, `portal_disconnect`, `portal_stop` (no tool starts the portal) |
| Layout | The layout preset pulldown (shown only when the project has presets), the layout modes, **+** to add a view (the hidden breakpoints, **Add all** and **New size…**, [Add and remove views](grid-and-views#add-and-remove-views); below them under **Devices & engines** the same rows as [≡ › Devices & engines](#devices-and-engines)), save as preset, focus mode with previous/next and zoom to fit ([Layouts](layouts)) | `⌘ L L`, `⌘ L F`, `⌘ L Z`, `⌘ V +`, `⌘ V *` | `layout_set`, `view_add`, `view_add_size` |
| Environment | Switches between local, staging, live ... and keeps the path ([Environments](sessions-and-environments)) | `⌘ E E` | `environment_set` |
| Bookmarks | The project's bookmarks, grouped; **Bookmark this page** ([Bookmarks](bookmarks)) | `⌘ P B`, `⌘ P K` | `bookmarks_list`, `navigate`, `config_set` |
| Emulation | The **page colour scheme** (sun: light, moon: dark), reduced motion and reset for the active view; **Shift+click** applies to every view ([Emulation](emulation)). The sun and moon change only what the pages see as `prefers-color-scheme`, never rBrowser's own theme, and their tooltips say so | `⌘ V C`, `⌘ V M`, `⌘ V R` | `emulation_set` |
| Trust badge | Shown while the project is not trusted; opens the trust page ([Workspace trust](workspace-trust)) | `⌘ , T` | - |
| Recording | Shown while the recorder runs, with the number of steps, a pause/resume button and **Stop**, which saves the recording ([Recorder](recorder)) | `⌘ F P`, `⌘ F T` | `recorder_stop` |
| Checks | A [split button](#split-buttons): runs all checks ([Checks and findings](checks)) | `⌘ K K` | `checks_run` |
| Settings | Opens the settings window ([Settings](settings-window)) | `⌘ , ,` | - |
| Plugin panels | Off by default. A switch: opens the [plugin panels](devtools-panels#dock-the-panels-in-the-window) - docked at their size, or their own window - and folds them back to the icon rail; lit while they are open, its icon shows the side they dock at, a dot while a panel a command opened waits in the rail | `⌘ P Z` | `panels_dock` |
| Main menu ≡ | Always at the right end: every function of rBrowser by name ([below](#the-main-menu)) | `⌘ P T` | - |

The MCP tools are described in [MCP tools](mcp-tools).

**Portal button in the toolbar** (`ui.toolbar.portalButton`, Settings › General › Appearance, on)
removes only the button; the portal still starts with `⌘ S P`, from the command palette, the main
menu (≡ › Sync › Portal) and in the Portal panel.

**Plugin panels switch in the toolbar** (`ui.toolbar.panelsToggle`, Settings › General ›
Appearance) is **off** by default: the panels open from their icon rail beside the views, from
the commands, from ≡ › Panels and with `⌘ P Z`. Switch it on to get the button. A settings file
that never set the key follows the default; one that saved *on* keeps the button.

## Activity bar

A narrow strip (28 px) **below the toolbar** holds the controls of what runs. It is always
there, empty while nothing runs, so the views and panels never move when a check, a recording
or a video starts and ends. It never covers a view, and it never appears in a screenshot or a
video of a view.

Each running activity has one entry, side by side: its icon, its state in words and its
controls. The main control (Stop, Cancel, Play last, Disconnect, Resync, Reset) carries its word; the
others are icons with a tooltip that names the shortcut. In a narrow window an entry shrinks to
its icon and a counter; its full state is its tooltip.

| Activity | The entry shows | Controls | Keys |
| --- | --- | --- | --- |
| Video recording | the time and the views recorded | **Stop** saves the video ([Video recording](video)) | `⌘ C V` |
| Recorder | the recording's name and steps, or *Paused* | Pause / Resume, Add check (the next click picks the element), **Stop** ([Recorder](recorder)) | `⌘ F P`, `⌘ F K`, `⌘ F T` |
| Recorder, just stopped | *Recorded "name"* | **Play last** plays it in its views; the entry stays until you play it, close it or start another recording | `⌘ F Y` |
| Flow run (a played recording too) | the flow, how many of its views are through, the step each view is at ("step n/m"), and the flows of *Run all* still waiting | Open the results, **Stop** ends the run and the waiting flows ([Playwright flows](playwright-flows)) | `⌘ F O`, `⌘ F X` |
| Check run (Lighthouse too) | the jobs through so far | **Cancel** ([Checks and findings](checks)) | `⌘ K Q` |
| Portal | the number of paired devices | Devices (the Portal panel), a new QR code to pair, **Disconnect** stops the portal ([Portal](portal)) | `⌘ P D`, `⌘ S Q`, `⌘ S P` |
| Views out of sync | how many views and which | **Resync** loads the active view's page in them ([Sync](sync)) | `⌘ S R` |
| Clock and animations | the clock ("Clock stopped at ...", "Clock from ... at 2x") and the animation rates per view | **Step** moves stopped animations on, **100 %** lets them run again, **Real time** gives the pages the real clock back ([Emulation](emulation#clock-and-animations)) | `⌘ S T`, `⌘ O J` |
| Forced states | the pseudo-class states forced and the views they are forced in ("Forced :hover in mobile, tablet") | **Reset** takes every forced state back in every view ([Force a state](devtools#force-a-state)) | `⌘ D Q` |
| Plugin progress | the plugin and how far it is ("Width sweep: 40 of 160"), or *working*; several plugins as one entry with "n more plugins" | **Cancel** runs the plugin's own cancel command ([Width sweep](checks#width-sweep), [Plugins](plugins#progress-in-the-activity-bar)) | the plugin's |

**Close an entry.** The **×** at the end of an entry moves it to the toolbar: it stays there as
its compact indicator - icon, counter and its main control - until the activity ends, and a
button beside it shows it in the activity bar again. The recorder's indicator has its pause and
**Stop** buttons, views out of sync show as **Desynced (n)** beside **Sync**, the portal as the
**Portal** button. The next time the activity runs, its entry is in the bar again. The **×** of
a flow run only moves it there: the run goes on, with **Stop** in reach.

**Settings › General › Appearance**:

| Setting | Values | What it does |
| --- | --- | --- |
| **Activity bar position** (`ui.activityBar.position`) | **Top** (below the toolbar, the default), **Bottom** (above the status bar) | Where the bar stands while something runs. At the bottom it is shown even while the status bar is hidden |
| **Activity bar** (`ui.activityBar.mode`) | **Activity bar, always there** (the default), **Activity bar while something runs**, **Toolbar indicators only** | While something runs, the strip appears and the views move by its height until the last activity ends. With indicators only, no bar is drawn and the views never move: every running activity shows as its compact indicator in the toolbar |
| **… in the activity bar** (`ui.activityBar.show.video`, `.recorder`, `.flows`, `.checks`, `.portal`, `.desync`, `.time`, `.forcedStates`, `.plugins`) | on (the default), off | Off, that activity has no entry in the bar and shows only as its indicator in the toolbar |

## Split buttons

DevTools, Screenshot, Video and Checks are split buttons: a click on the icon runs the main
action, the small arrow beside it opens a menu with the rest.

| Button | Click | Arrow menu |
| --- | --- | --- |
| DevTools | Opens or closes DevTools for the active view | Inspect element, Open DevTools, dock: bottom / right / window (radio), next dock position, DevTools follow the active view (check), reset forced states, Vue / React DevTools (with the plugin), Web Vitals (check), resources (check), the DevTools commands of plugins |
| Screenshot | A screenshot of the active view | Element, all views (viewport), full page, overview; next delay, hide cookie banners (check), freeze animations (check), clean preview, edit the last screenshot |
| Video | Starts or stops a video of the active view | All views, the Videos panel, start the recorder |
| Checks | Runs all checks | Cancel, every check of the enabled plugins, analyse breakpoints, Findings |

The tooltip of each half names what it does and its shortcut.

## The main menu

The **≡** button at the toolbar's right end is always there; `⌘ P T` (`ui.toolbar.overflow.open`)
opens it from the keyboard. It holds every function of rBrowser - nothing is reachable only by a
shortcut:

1. **Command palette…**
2. What left the toolbar row in a [narrow window](#in-a-narrow-window): buttons by name, switches
   with a check mark, a pulldown's choices under its name with the one in effect checked.
3. **Bookmarks**, directly: the project's bookmarks by group (25 at most), **Bookmark this page**,
   **All bookmarks…** and **Make the bookmark follow the environment** ([Bookmarks](bookmarks)).
4. Submenus:
   - **View** - add a view, a size, a print view; remove; size, breakpoint steps, engine;
     **Page zoom ›**; **View scale ›** (the view's scale in its cell); **External windows ›**;
     next / previous view; back, forward, reload all; breakpoint bar, vitals bar, status bar,
     throttle hidden views (checks)
   - **Devices & engines** - Android devices, the adb download, Safari and iOS
     ([below](#devices-and-engines))
   - **Layout** - Grid / Horizontal / Split / Canvas / Focus (radio), next / previous in focus,
     **Zoom to fit**; **Layout presets ›** (radio, save as new preset); **Split ›**; **Canvas ›**
     (zoom in, out, 100 %, centre, place); minimap (check); **Breakpoints ›** (analyse, append
     detected, the detected sizes)
   - **Sync** - sync, scroll, focus (checks), this view, this view's navigation (checks),
     resync, skip next click; page API, UA suffix, message bus (checks); **Portal ›** (with
     **Present the page over the internet**, [Portal](portal))
   - **Emulation** - **Page colour scheme ›** (light, dark, toggle), reduced motion, offline,
     location, time zone, CPU; reset the view, reset all views
   - **Environments** - the environments (radio); **Compare environments ›**; **Sessions ›**
   - **Capture** - **Screenshot ›**, **Video ›**, **Visual regression ›**, **Sitemap ›**
   - **Checks** - as the Checks button
   - **Overlays** - every overlay of the enabled plugins
   - **Tools** - **DevTools ›** (as the DevTools button), **Reload ›** (CSS only, pause hot
     reload), **Engines ›** (restart the view's engine, the sidecar, the WSL helper, Firefox,
     WebKit, update engines)
   - **Flows** - run, run all, rerun last, cancel, results, the Flows panel; **Recorder ›**; copy
     the Playwright snippet
   - **Panels** - the plugins' panels, Findings, message history, plugin panels; dock left /
     right / bottom, undock, collapse, close
   - **Plugins & extensions** - list, catalogue, install, enable, disable, remove, resume,
     updates, trust a key; **Extensions ›**; **ffmpeg ›**
   - **App** - Settings, Settings › Plugins, keyboard shortcuts; **rBrowser theme ›** (System /
     Light / Dark); **Workspace trust ›**; open a project folder, set up a new project, recent projects; reload the configuration; **MCP ›**
     (**Connect an AI agent over MCP...**, on/off, copy the client configuration, **MCP code mode
     settings**, **Open MCP scripts folder**); **CDP endpoint ›** (copy, new token); diagnostics
     ZIP; Handbook; About

Each row shows its shortcut: a direct one (`Ctrl+Shift+1`) right-aligned, a leader chord
(`Ctrl+Shift+Space L G`) after the label. A plugin's commands appear in the submenu of their
leader group as soon as the plugin is enabled. The menus are native: they follow rBrowser's theme
and carry no icons. A menu with more rows than fit ends in a row *N more entries in the command
palette…*, which opens the [command palette](command-palette), where every command is.

A row that acts only in one state is greyed out elsewhere: **Layout › Split ›** only in split
mode; **Layout › Canvas ›** (zoom, place) only on the canvas, its centre on the canvas and in
horizontal mode; next / previous in focus only in focus and horizontal mode; **Flows › Recorder ›**
pause, stop and check only while a recording runs; **Capture › Sitemap ›** cancel only while a
capture runs, and the gallery once there is a capture - running, cancelled or done; both act on
the capture that runs from the moment it starts. The minimap row works in every mode. The rows of **Plugins & extensions** that
list, install, enable, disable, remove plugins or trust a key open
[Settings › Plugins](plugins#the-list-of-your-plugins), where that is done; a panel row in
**Panels** unfolds the [docked panels](devtools-panels) at that panel.

A **dot** on ≡ means a control that left the row reports something - a recording that runs, sync
paused for Browsersync, a restricted workspace; the notice is the greyed line in the menu.

### Devices and engines

**≡ › Devices & engines**, and the end of the toolbar's **+** menu under the same heading, hold
the devices and engines beyond the built-in Chromium ([Engines](engines)):

- **Add Android device ›** lists the devices adb saw, each with its state - *ready*, *not
  authorized - allow USB debugging on the phone*, *offline*, *no USB permission*; only a ready
  device can be chosen and becomes a view. rBrowser asks adb again each time one of the two menus
  opens; until the first answer the row reads *Looking for devices…*. With no device it reads
  **No device - how to connect…**, which opens [Connect a device](engines#connect-a-device),
  and **Try again** looks again and adds the one ready device.
- While **Android devices** (`engines.android.enabled`) is off, the row reads *Android devices
  are off - switch them on in Settings › Engines › Android devices…* and opens that setting.
- **Download adb** opens the bar with Google's terms first; the Android Platform Tools are
  fetched only after **Accept and download**.
- **Safari for the active view** and **iOS simulators and devices…** work on macOS; elsewhere
  they are listed greyed with *(macOS only)*.

## Theme or page colour scheme

Two settings sound alike and do different things:

- **rBrowser theme** (`ui.theme`; ≡ › App › rBrowser theme, or **Theme** under **Settings ›
  General › Appearance**) colours rBrowser itself: the toolbar, the status bar, the settings, the
  plugin panels, the canvas board, the label strips, the menus and the title bar. The choices are
  **System** (with what Windows uses now, *System (Windows: dark)*), **Light** and **Dark**, the
  one in effect checked. `⌘ V 0` steps through the three, `⌘ V =` goes back to System. The pages
  in the views do not change.
- **Page colour scheme** (the plain sun and moon in the emulation group, named *Page colour
  scheme: light* and *Page colour scheme: dark* in their tooltips and in ≡ › Emulation,
  `⌘ V C`) tells the pages in the active view - every view with **Shift+click** - to render light
  or dark, as `prefers-color-scheme`. rBrowser's own colours do not change.

## In a narrow window

> **Built for 0.8, not accepted on Windows yet.**

The toolbar never cuts a control off: the address bar, back / forward / reload and ≡ always
stay. As the window gets narrower:

1. The wide pulldowns (layout preset, environment, bookmarks) shrink to their icon; the tooltip
   names what is chosen (*Environment: staging*), and a click opens the same menu.
2. What still does not fit moves into the [main menu ≡](#the-main-menu), group by group: the
   canvas minimap first, then bookmarks, environments, checks, emulation, … and Settings, the
   trust badge and the plugin panels switch last. Its entries are the same controls, so each does
   what its button does; a pulldown shows its entries under its name, the one in effect checked
   (the environments, the layout presets, the bookmarks).
3. The address bar keeps at least 240 px; below that the logo goes first.

The portal button is one more group that leaves the row. Off it is one entry in ≡, *Portal: off*,
that starts the portal; on, its menu rows stand in ≡ under its name, the devices under their
heading as in the button's menu.

An entry that opens a panel of its own (the emulation extras) brings its group back into the
toolbar while the panel is open, or reads "(needs a wider window)" where there is no room for it.

**Toolbar in a narrow window** (`ui.toolbar.overflow`, Settings › General › Appearance): `menu`
(the default) as above, or `wrap` for a **second toolbar row** - the views move down by its
height, and only what two rows cannot hold goes into ≡. In a very narrow window the address
bar then takes the first row alone.

## Address bar

- Type `localhost:5173` or `example.com` - rBrowser adds the scheme: `http://` for local hosts
  (`localhost`, IP addresses, `*.test`, `*.local`, ...), `https://` for everything else. There is
  no search: text that is not an address is refused with a note.
- `javascript:`, `data:`, `blob:` and other schemes are refused; `http:`, `https:`, `file:` and
  `about:` pass.
- While you are not typing, the bar shows the address of the active view.

## The pulldowns

**Layout preset**, **Environment**, **Bookmarks** and the main menu **≡** are pulldowns of one
kind: a button that shows what is in effect (the preset, the environment; *Bookmarks* for the
bookmarks) with a small chevron - ≡ is an icon - and a menu that opens right below it. The menu
is drawn by Windows in rBrowser's theme, light or dark like the rest of the window, stays inside
the window and checks the entry in effect.

- Open it with a click, **Enter**, **Space**, **Arrow down/up** or **F4**; **Esc** closes it
  without a choice, and the focus goes back to the button.
- Choosing any entry applies it, the one in effect included, so the first or only preset can be
  chosen again. While none is in effect the button reads **No preset** or **No environment**;
  without presets the layout pulldown is not shown, without environments or bookmarks the button
  is greyed (**No environments**, **No bookmarks**).
- Every preset and environment is listed and chosen like any other, however long its name.
- **Bookmarks** are grouped under their group's name, a line between two groups; a bookmark that
  follows the environment shows its path. A bookmark without a URL is listed but greyed. The list
  follows the project config at once: a bookmark you set, change or delete is in it without a
  restart, from `config.local.json` too.
- **Long bookmark lists**: the menu shows up to 100 lines. With more bookmarks its last line reads
  *N more bookmarks - search them all* and opens the bookmark search (`⌘ P B`), which finds every
  bookmark by label, group, path or URL.

## Status bar

> **Built for 0.8, not accepted on Windows yet.**

Every message of rBrowser - an error, a warning, a notice, a success - appears in the **status
bar** at the bottom of the window, below the grid; it never covers a view. The toolbar shows no
message text beyond the error of an action you started ([Errors at the top](#errors-at-the-top)).
Messages come from the address bar, the commands, the
plugins and checks, hot reload and the WSL helper, workspace trust and updates - for example a
request the core refused, a shortcut that could not be saved, or the hint that the built-in
Chromium is more than six weeks old (switch that hint off under **Settings › General ›
Updates**).

**On the left** the bar shows the latest message with its level as an icon **and** a word
(*Error*, *Warning*, *Info*, *Success*), its time and its text on one line across the window;
the tooltip holds the whole text when it is longer. A message about a setting has a
**Setting** button that opens the place it is about in the settings window: a single setting at
its field, highlighted and focused; a message about an area - the sitemap capture, the
environment comparison, visual regression, captures - opens that section on its tab, ringed (the
sitemap capture's at **Settings › Capture › Sitemap**). A message whose text names a settings
path has the button too - "Settings › Engines › Node runtime", or a path that starts with a
category's name, such as "Engines › Safari" or "Capture › Sitemap" - also when that text is the
reason of a failure - in the status bar, its history, the [error toast](#errors-at-the-top) and MCP
`status_messages`. A message shows the sentence of an error,
never its internal code ("The sitemap capture did not start: a sitemap capture is already
running"). The close button dismisses the message.

Every command that starts a run in the background says so at once, and its end follows as a
message of its own:

| Command | The message at its start |
| --- | --- |
| A plugin's check (Lighthouse, accessibility, SEO, PWA, fonts, outline, coverage, error report) | "*command*: running..." |
| Environment comparison | "Environment comparison started: N shots to take. ..." |
| Visual regression: compare, save baselines | "Comparing N views with their baselines..." / "Saving N views as baselines..." |
| A screenshot without a delay | "Taking the screenshot..." (with a delay, the countdown) |
| Restart the Node sidecar | "Restarting the Node sidecar...", then "The Node sidecar restarted." or the error with its **Setting** |
| Update the Playwright browsers (`engines.update`) | "Downloading the WebKit browser for Playwright...", then the progress |
| Restart the WSL helper | "Restarting the WSL watch helper...", then "WSL watch helper restarted: *state*." |
| Check for updates of rBrowser, the plugin catalog, the extensions | "Checking ..." |
| Save the diagnostics ZIP | "Saving the diagnostics ZIP..." |
| [Sitemap capture](sitemap-capture#while-it-runs) | "Sitemap capture started: N pages × M breakpoints, K shots", and the sitemap bar |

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
| **Show errors at the top** (`ui.notifications.errorToast`) | on | The error of an action you started shows in the toolbar's strip as well ([below](#errors-at-the-top)) |

AI agents read the history with `status_messages` (`limit`, 1 to 1000, default 50; `level`):
the newest messages first, each with its level, text and the setting it is about. It is a read
only, and tokens in a message are masked.

### Errors at the top

When an action you started fails - adding a device, starting a view, a
menu row, a toolbar button or a leader chord - its error also shows as a toast in the toolbar's
strip, at the right beside ≡, never over the views: the level as an icon and a word, the
sentence (the whole text in its tooltip) and the message's buttons, **Retry**, **Settings** or
**Download**. It goes after ten seconds unless the pointer or the focus is on it; its close
button or **Escape** closes it at once. The status bar keeps the message either way. **Show
errors at the top** (`ui.notifications.errorToast`, Settings › Layout › Status bar, on) off
leaves errors to the status bar alone.

## Keyboard

Every control is reachable with **Tab** and has a visible focus; dropdowns are native menus that
open over the views and leave nothing behind when they close. A switch that is on (pressed)
carries a ring as well as its colour.

**Tab goes round the window:** from the toolbar's last control into the active view, from the
page's last element into the status bar, and from there back to the toolbar; **Shift+Tab** goes
the other way. A part that is hidden is skipped. The plugin panels, the canvas board and the
settings and page windows are not in the ring - click into them or use their shortcut. The toolbar follows rBrowser's
theme (`ui.theme`, [above](#theme-or-page-colour-scheme)): the system's light or dark mode by
default, or the one chosen in ≡ › App › rBrowser theme or under **Settings › General › Appearance**.

**Contrast and motion.** Text and controls meet WCAG AA contrast in both themes - the light theme
uses darker shades of its colours - in the shell and in the plugin panels alike. When Windows
has **Animation effects** off (*Settings › Accessibility › Visual effects*), rBrowser's own
transitions and animations are off too; the pages in the views follow their own
`prefers-reduced-motion` ([Emulation](emulation)).

The full list of keys is [Keyboard shortcuts: every command](keyboard-shortcuts).
