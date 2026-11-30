# Settings

Everything rBrowser can do is set in one place: the **settings window**. It is a window of its
own beside the main one, so it never covers a view. Open it with `⌘ , ,` (`settings.open`) or
the **Settings** button in the [toolbar](toolbar). `⌘` is the leader `Ctrl+Shift+Space`.

The window is generated from rBrowser's settings schema, so every setting appears in it, each
exactly once. The full list, with defaults and allowed values, is
[Settings reference](settings).

## Categories

The categories sit in a navigation list on the left, always in this order:

General, Project, Breakpoints & Devices, Layout, Sync, Emulation, Engines, DevTools & Debugging,
Reload & Files, Network, Capture, Checks, Automation, Security & Privacy, Plugins, Keyboard
Shortcuts, Advanced, About.

Pick one and its sections appear on the right, each as a **card** with one heading. A category
without settings yet says so. **About** is the exception: it shows the versions and licences
instead, see [About and licences](about).

## Sections as tabs

Every category with more than one section shows **one section at a time**, in tabs above the
cards, so you do not scroll through fields that belong elsewhere - Layout, for example, has the
tabs Layout presets · Grid · Zoom · Focus mode · Further modes · Pop-out. A category of one
section stays one page.

Below 640 px the settings window shows its categories as a select above the content, with the
search and **Only changed** beside it, so the tab row keeps the full width.

The tabs stay **one row** at every window width. Where they do not fit, the row scrolls sideways
with a back and a forward button at its ends, and the tab you are on is always scrolled into
view, after a click, the arrow keys, a deep link or a resize; tabs never wrap or overlap. The
same row serves the categories, the groups of Keyboard Shortcuts and About.

The arrow keys move between tabs. Each category remembers the tab you left it on. The tab you are
on is part of the window's address (for example `#/settings/layout?tab=grid`), so a
[deep link](#deep-links) to a setting opens its category **and its tab**. **Search settings** and
**Only changed** list their hits from every tab at once, with the tabs hidden.

**Sections as tabs** (`settings.sectionTabs`, General › Settings window, on) puts every section of
a category on one page again.

**Plugins** has three tabs of its own: **Installed** (running, paused, waiting for workspace trust,
or switched on again for the next start), **Disabled** (switched off, failed to load or refused,
each with its reason) and **Settings** (the plugin system's keys under *Installed plugins*, then
one card per plugin, headed by the plugin's name). Installed and Disabled carry their count once
the list has loaded. A plugin you switch off moves to Disabled at once, and the focus stays in the
list. A deep link to a key of the Plugins category opens Settings. See
[The list of your plugins](plugins#the-list-of-your-plugins).

A plugin's settings and commands read in the plugin's own words everywhere - its settings'
labels and help, its commands' titles in Keyboard Shortcuts, the command palette, the which-key
bar and the tooltips - never as a raw key such as `plugin.fonts.commands.check`.

## Fields

Every setting gets a control for its type:

| Type | Control |
| --- | --- |
| On or off | A switch |
| Number | A number field, held to its minimum and maximum, with its unit beside it (*ms*, *s*, *px*, *%*, *MiB*, *fps* ...); a small count without a unit (up to 1000 steps) also has minus and plus buttons |
| Text | A text field |
| A fixed choice | A drop-down |
| Text with known values (`navigator.platform`, a locale, a time zone, axe tags) | A text field that proposes the known values in a list as you type; choose one or keep typing - the value stays free text |
| Something the project or rBrowser names (a plugin, a plugin's panels or page scripts, a check rule, an environment, a breakpoint) | A pick list ([below](#pick-lists)) |
| A list with a fixed set of entries (the Lighthouse categories) | One checkbox per entry, in the schema's order; a value the schema does not know stays, with **Remove invalid value** |
| List | Entries with **Add**, **Remove** and move up / move down |
| List of objects (breakpoints, device presets, grid cells, environments, layout presets) | One line per entry that opens to edit ([below](#lists-of-breakpoints-presets-and-cells)) |
| A colour (the overlays' colours, the rulers' and guides' colours) | A swatch button and a hex field. The button opens a colour picker in a popover, with an opacity slider where the setting takes `#rrggbbaa`; the picked colour is saved when the popover closes. The hex field takes a value typed and saves it on Enter or when you leave it |
| File path (Node, Firefox, ffmpeg, the WSL helper) | A text field and **Browse...**, which opens the Windows **file** dialog |
| Folder path (capture, flows, recorder, Playwright browsers, Firefox profile, mocks, an extension's folder) | A text field and **Browse...**, which opens the Windows **folder** dialog |

**Choices by name.** Every drop-down, every list of checkboxes and every rule's severity shows
its choices by name - *System*, *Light*, *Dark*; *Microsoft Teams* and *iMessage* among the SEO
preview platforms - in rBrowser's own settings and in the plugins' alike. The id the file stores
(`msteams`) appears only with **Show setting keys**, in brackets after the name.

Every path setting has its dialog, the ones inside a list entry too. Cancel leaves the value as
it was. A folder you pick inside the open project is stored relative to it for a project setting
(`.rbrowser/out/shots`), as the project file wants it.

A change applies **at once**, without a restart (for example `layout.gap` in the grid or
`logs.level` in the log), also for a project on a WSL share and for a plugin switched on or off.
The few keys that need a restart for a technical reason (the Chromium sandbox, extensions,
persistent session cookies, the network switches) say *Applies after a restart of rBrowser* under
the field; once changed, **Restart now** closes rBrowser and opens it again with the same project
(`app.restart`, `⌘ , S`). A typed value is saved when you press **Enter** or leave the field,
never per keystroke. rBrowser writes only the key you changed; the rest of the file, its
order and its formatting stay as they were.

A value that is not valid - a negative width, a number above the maximum, a choice that does
not exist - is shown in red at the field with the reason, and **nothing is saved**. A list never
saves an empty entry: **Add** adds one only with text, and an entry you empty is dropped.

## Pick lists

Where rBrowser knows the values, you choose them by name instead of typing an id: the plugins
to switch off (`plugins.disabled`), the plugins whose panels or page scripts are hidden
(`plugins.panelsHidden`, `plugins.pageScriptsDisabled`), the rule overrides (`checks.rules`), and
the environments and breakpoints of the environment comparison (`envCompare`). Each chosen entry
shows its name with its id below and a remove button. The **Add …** list (**Add plugin**, **Add
rule**) offers what is not chosen yet, searched by name or id as you type, and adds your choice at
once; a rule of a plugin that is not loaded can be typed in. The lists follow the project while
the window is open: a plugin loaded or an environment added appears without reopening the
settings.

**Rule overrides** is one row per changed rule, the rule beside **Off**, **Error**, **Warning**
or **Info**; with none changed it says **No rule changed**. The check rules take a moment to
collect and read **Loading…** until then. An entry whose plugin, panel, rule, environment or
breakpoint no longer exists stays and reads **Not found**, so nothing is lost silently; an entry
that is no text at all (a hand-edited file) reads **Not allowed** until you remove it. A value in
a config file outside the values a setting allows is ignored and reported as a config problem.
In a list of checkboxes (the Lighthouse categories) it stays as a box of its own with **Remove
invalid value** beside it.

## A setting's key

Every setting has a key - `sync.scroll`, `updates.channel` - which the config files, MCP's
`settings_set` and a colleague's message use. The window shows it on request: it is in the
tooltip of the setting's title, and a copy button appears beside the title when you point at the
setting or move the focus into it (**Key copied** confirms). **Show setting keys**
(`settings.showKeys`, General › Settings window, off) prints every key under its title and the
id of every choice in brackets after its name. The search finds a setting by its key either way.

## Help for every setting

Every setting has a **help icon** beside its label. Its tooltip is the help text - what the
setting is for, what it does, an example - followed by **Default:** and the default from the
schema, so the two never drift. Click the icon and the same text opens as a paragraph under the
field; click again to close it. **Search settings** finds the help text too, so a word from the
explanation finds the setting. AI agents get the same text as `help` in `settings_get`.

## Lists of breakpoints, presets and cells

Breakpoints, device presets, the grid's cells, environments, layout presets and bookmarks are
lists of objects. Each entry is **one line** with a summary of what sets it apart - a breakpoint reads
`mobile · 375 × 667 · DPR 2 · Chromium · Touch`, a cell `mobile · column 1, row 2` - and opens
with a click, **Enter** or **Space** to show its fields.

- **Add** appends a new entry that can be saved at once, **Duplicate** copies one below itself.
  A new device preset is `device` (`device-2`, ... when taken), mobile, 390 × 844, pixel ratio 3,
  touch on; a breakpoint `breakpoint`, 1280 × 800; an environment `environment`,
  `http://localhost:3000`; a bookmark `home`, *Home*, path `/`. Other lists start with every
  required field at its default or first allowed value.
- Every line has a **trash icon** beside its move buttons, and the open entry a **Delete**
  button. Both ask in place under the entry - **Delete this entry?** with **Delete** and **Keep**;
  **Escape** or **Keep** keeps it and returns the focus to the trash icon. There is no browser
  dialog.
- Move an entry with its move up / move down buttons, or **drag** it by its handle.
- An empty list says so.

**Deleting a breakpoint** also removes every place that names it, in `config.json` and
`config.local.json`: the grid cells (in layout presets too), the hidden views (`layout.hidden`, a
preset's `hidden`), the split sides and canvas positions, a focus preset's `focus` and
`envCompare.breakpoints`. The confirmation says what goes along, for example *Also removed from
2 layout cells and 1 list of hidden views.* The MCP tool `breakpoint_remove` (`id`, `scope`) does
the same and answers `{ "removed": id, "references": { "cells", "hidden", "other" } }`.

Every change is written to the file the list belongs to, like any other field (below).

**Settings › Layout › Grid** also shows a small **preview of the grid**: its columns and rows, and
each cell with its breakpoint's name.

## Where a value comes from, and where it goes

Each field carries a badge that names the origin of the value in effect:

| Badge | The value comes from |
| --- | --- |
| *Default* | rBrowser's built-in default |
| *User* | Your user settings, `%APPDATA%\rBrowser\settings.json` |
| *Project* | `.rbrowser/config.json`, checked in and shared with the team |
| *Local* | `.rbrowser/config.local.json`, this machine only |

Local wins over Project, Project over User, User over the default.

Below a project setting, the **Save to:** radio buttons choose where a change goes: **Project
(config.json)** or **This machine only (config.local.json)**. They start where the value is
stored now. User settings always go to your user settings.

Some settings are **local only**, for example `network.ignoreCertificateErrors` and
`network.proxy`. For them the project choice is locked, with the reason: they may switch off
security checks or redirect traffic, so they never go into the shared `config.json`. Without an
open project, neither project choice is available.

## Find a setting

- **Search settings** searches the label, the key and the description: `scroll` finds
  `sync.scroll`. The results come from every category and every tab, with the count on top;
  **Show in** *category › section* at a result switches to its category and tab.
- **Only changed** shows only the settings that are not at their default.

## Reset

- The reset button at a field (**Reset** *setting*) removes your value from the file it came
  from, so the next one in line applies again.
- **Reset section** resets every changed setting of that section.

The origin badges, **Only changed**, the reset buttons and the JSON view work the same on every
tab.

When rBrowser refuses a write - a breakpoint a cell still uses, a value the project file does not
accept - the reasons stand at the top of the window with the setting's name and **Show the
setting**, as well as at the field, until the setting is saved or the notice is closed.

## Settings of plugins

A plugin's settings stand in the category the plugin names (the API client's under **Network ›
API client**), edited and linked like rBrowser's own; they come and go as a plugin is installed,
removed or switched on or off. Values that are secrets, such as the API client's private values,
are no setting: the settings window does not show them - not in a category, a search, **Only
changed** or the JSON view. They are edited where the plugin edits them (the API client's
**Variables** tab), a link to them opens that place, and MCP shows `***` for each value.

## The JSON view

**Show JSON** opens a read-only view of the settings as JSON. Choose what it shows - **In
effect**, **User**, **Project** or **Local** - and **Copy** it to the clipboard. Keys (bold),
strings, numbers, booleans, `null` and punctuation have colours of their own in both themes;
**JSON view syntax colours** (`settings.jsonHighlight`, General › Appearance) switches them
off, and so does **Syntax colours** (`ui.syntaxHighlight`, the same section), which covers all
code rBrowser shows ([Syntax colours](devtools-panels#syntax-colours)). Copy always
delivers the plain JSON.

## Deep links

Every setting has a link of the form `rbrowser://settings/<key>`, for example
`rbrowser://settings/sync.scroll`; the [Settings reference](settings) lists the link
of each one. A link opens the settings window at that setting's category and tab, scrolls it into view,
highlights it and puts the focus on it. `rbrowser://settings/<category>` opens a category.

The command `settings.open` takes the key as an argument (`settings.open { key }`) and opens the
window the same way. `key` can also name an area: a category (`capture`) opens the category, a
section id (`sitemap`) opens that section on its tab and rings it, and a key prefix (`visual` for
`visual.*`) the one section all its keys sit in, else the category they share - as a status bar
message's **Setting** button does.

Wherever rBrowser names a setting in a text - a panel's hint, the setup wizard, the Portal
panel's off hint, a plugin's notice - **Open the setting** beside the text opens the window at
that key the same way.

A link to a key no setting has opens the window with a notice naming that key - never another
page. A link to a plugin's setting made while the plugins still load opens that setting once they
are in.

## Theme, links and the plugin panels

> **Built for 0.8, not accepted on Windows yet.**

Under **Settings › General › Appearance** (user settings):

| Setting | Default | What it does |
| --- | --- | --- |
| **Theme** (`ui.theme`) | `system` | `light`, `dark`, or `system` to follow Windows - for all of rBrowser's own surfaces: the toolbar, the status bar, the settings, the plugin panels, every window and also the native parts (the canvas board, the label strips, the menus, the frame and the title bar). It changes without a restart; also in the main menu (≡ › App › rBrowser theme) and with `⌘ V 0`. The pages in the views keep their own colour scheme; [emulation](emulation) sets that |
| **Plugin panels switch in the toolbar** (`ui.toolbar.panelsToggle`) | off | The switch at the right end of the toolbar that opens the [plugin panels](devtools-panels#dock-the-panels-in-the-window) and folds them to their icon rail again; off by default, since the icon rail beside the views opens them. A file that never set the key follows the default; a saved *on* stays |
| **Open links in** (`ui.openLinksIn`) | `system` | Where a link from rBrowser's own surfaces opens - a finding's help page, a plugin panel's link: `system` your default browser, `activeView` the grid's active view (with navigation sync on, every view), `ask` asks each time. Only `http` and `https` links open |
| **Follow the Windows text size** (`ui.followWindowsTextSize`) | on | rBrowser's own windows grow with the Windows text size (see [Text size](#text-size) below); off keeps them at 100 %. The pages in the views are not affected |

Under **Settings › Plugins › Installed plugins**, how the docked plugin panels behave
([Dock the panels](devtools-panels#dock-the-panels-in-the-window)):

| Setting | Default | What it does |
| --- | --- | --- |
| **Plugin panels position** (`panels.dock`) | `right` | Docked `right`, `left` or `bottom`, or `floating` in a window of their own |
| **Docked plugin panels** (`panels.dockState`) | `rail` | Now: `open` at their size, `rail` folded to the icon rail, or `hidden` |
| **Plugin panels at the start** (`panels.dockAtStart`) | `rail` | `rail`, `hidden`, or `last` as they were left |
| **Closing the panels** (`panels.closeTo`) | `rail` | What Close does: `rail` folds them to the icon rail, `hidden` hides them |

### Text size

rBrowser follows the Windows setting **Settings > Accessibility > Text size** (100 to 225 %).
At a larger size these grow by the same factor:

- the toolbar, the status bar and the message history,
- the label strip above and the breakpoint bar below every view (its text and its line),
- the settings window, the command palette and the docked panel area, including the folded
  icon rail,
- the content of the plugin panels (Console, Network, Lighthouse, Todo and the others), docked
  or floating,
- the canvas board's labels.

The views move to make room. A toolbar that no longer has room for every control puts the ones
that do not fit into its [main menu ≡](toolbar#the-main-menu), the same way a narrow window does (or a second row with
`ui.toolbar.overflow = wrap`). Nothing is cut off.

A change in Windows applies at once, without a restart.

**The pages in the views keep their size**: rBrowser shows what the page shows at its breakpoint.
To read a page larger, use the [page zoom](grid-and-views) (Ctrl+Plus inside a view).

To keep rBrowser at 100 % while Windows is larger, switch off **Follow the Windows text size**
(`ui.followWindowsTextSize`) here.

Not yet:

- The React and Vue DevTools panels keep their size.
- On Linux and macOS rBrowser stays at 100 %.

Tip: Ctrl+Plus, Ctrl+Minus, Ctrl+0 and Ctrl+wheel never zoom rBrowser's own interface - the
toolbar, the plugin panels and windows such as the sitemap gallery included; the text size is
the one way to make them larger.

## Settings › Keyboard Shortcuts

Every command of rBrowser is listed here with its bindings, **one tab per leader group**
(Breakpoints, Layout, Sync, ...), the first group open. `⌘ , K` (`shortcuts.edit`) opens this
page directly. A command shows its title - a plugin's command too, in the plugin's own words -
and its id (`layout.zoom_to_fit`) in the title's tooltip; **Show setting keys**
(`settings.showKeys`) prints the id under the title as well, and the search finds it either
way. Search the commands by text or by pressing their keys, or show **Only changed**: the hits
of every group are then listed at once, with the tabs hidden. **Flat list** shows every
command in one list without groups.

**Record a binding**: click **Record** at a command and press the keys.

- A direct combination (modifiers and one key) is complete with one press.
- A chord starts with the leader `Ctrl+Shift+Space`, followed by one or two keys. After the
  first key, **Enter** ends the chord; a second key ends it by itself.
- **Escape** cancels the recording.

Before a binding is saved, rBrowser checks it:

- A **reserved** combination is refused with the reason: shortcuts of the browser, DevTools,
  text editing or Windows, `Alt+<letter>` (pages use it for `accesskey`) and `Ctrl+Alt+<key>`
  (AltGr on German, French and Spanish keyboards).
- A combination that is **bound to another command** already opens a prompt in the command's
  row that names that command: **Replace** takes the keys from it, **Swap** (when this command
  had keys) hands it this command's old ones, **Cancel** (or **Escape**) keeps both as they
  were. The focus starts on **Replace**.

Remove a single binding with its remove button, reset a command to its default with **Reset**,
or everything with **Reset all**. Your bindings are saved in your user settings
(`shortcuts.bindings`).

**Export and import**: **Export** fills the text field with your shortcut file as JSON; copy it
from there. To import, paste a shortcut file into the field and click **Import**.

The leader waits for the next key until you press one or cancel with **Escape**, and the
which-key bar stays that long. **Leader timeout** (`shortcuts.leaderTimeoutMs`, `0` by default,
0 to 10000) under **Settings › Keyboard Shortcuts › Behaviour** sets a time in milliseconds after
which the chord ends by itself; `0` means no timeout. Every default key is listed in
[Keyboard shortcuts: every command](keyboard-shortcuts).

## The which-key bar

After you press the leader `Ctrl+Shift+Space`, a bar covers the toolbar strip and shows what you
have typed so far and every key that can come next: the groups (`B` breakpoints, `L` layout,
...) and, inside a group, its commands with their names. It takes no focus and no clicks; your
keys still go to rBrowser. The bar hides as soon as the chord has run or was cancelled with
**Escape**; it stays as long as you like, unless you set a **Leader timeout**
(`shortcuts.leaderTimeoutMs`, above).

The leader works with the keyboard focus in a page or the toolbar, and also where no page has
it - on the canvas background of the [canvas layout](layouts#canvas), on the window
itself, in a panel or an overlay without a page.
