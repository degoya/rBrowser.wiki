# First start: the setup wizard

The very first time you start rBrowser, a short setup opens in the settings window. It is
optional: every step can be skipped, **Skip setup** on every page closes it, and rBrowser works
fully without it - without a project it opens with a mobile and a desktop view.

The wizard opens by itself only once per person (not per project). It never reminds you and
never shows a badge. Open it again at any time:

- the command palette: **Set up rBrowser...**
- the shortcut `Ctrl+Shift+Space`, `,`, `W`
- the main menu `≡` › App › **Set up rBrowser...**
- **Settings › General › Start**, the button under **Setup wizard**

## Welcome

**Set up** walks through the steps; **Just start** closes the wizard.

## Plugins

The first-party plugins, grouped by category (Checks, DevTools panels, Overlays, Capture,
Tools), with a category filter and a search. Each shows its description, its size, where it comes
from (the repository or the bundle in the package) and the rights it uses. The recommended
plugins are ticked; **All** and **None** tick or untick what the list shows. Installed plugins are
marked **Installed**; untick one to remove it.

The rights the ticked plugins use are shown in the step - they are signed with rBrowser's own
key. One button carries out the step and says what it does: **Install 3 plugins & continue**,
**Remove 1 plugin & continue** or **Continue without plugins**. The install shows its progress per
plugin; a plugin that fails is named with **Retry**, the others are installed, and the step stays
open until you go on. At a fresh installation the chosen plugins are loaded right away, without a
restart; when they cannot be (the plugins were already loading), the step says they load at the
next start.

At a fresh installation no optional plugin loads until the wizard answers. **Skip setup**, **Just
start** or closing the wizard installs the recommended set, and so does the next start when the
wizard was closed without an answer. A choice made before stays
as it is. Without a network the wizard says so and installs from the bundle in the package.
**Settings › Plugins › Catalog** changes the choice afterwards; see
[Plugins](plugins#which-plugins-are-installed).

## Project

Sets up a project the way `rbrowser init` does: rBrowser writes `.rbrowser/config.json` (and its
`.gitignore`) into the folder you choose - never over an existing config.

- **Project folder**: **Choose folder...** opens the Windows folder dialog; a folder in WSL
  (`\\wsl.localhost\<distro>\...`) works too. A project rBrowser was started on without a config
  is proposed.
- **Dev server address**: where your dev server runs, e.g. `http://localhost:5173`; the usual local
  addresses are proposed. Every view opens it first.
- **Breakpoints**: the breakpoint analyser's proposal for that address (it reads the site's
  stylesheets), a mobile and a desktop view, or one view per device preset you tick. With an
  address the analyser is chosen and runs by itself as you type.

The analyser says what it found - **The analyser found 6 breakpoints in 4 stylesheets** - or why it
has no proposal: the address cannot be reached or does not answer in time, the page has no
stylesheets, nothing in them sets a breakpoint, or the Breakpoint analyser plugin is not installed
or failed. **Try again** asks it once more; **Use mobile + desktop** takes the two default views.
Nothing the analyser could not find is written without your choice.

The views and the config are shown exactly as they will be written. **Write config & continue**
writes `.rbrowser/config.json` and goes on; **Continue without a project** writes nothing. A folder
that is not the open project becomes a recent project, and **Open project** starts rBrowser on it.

### Open or set up a project from the app

Started from the Finder, the Dock or the Start menu, rBrowser has no project; the settings stored in
a project (Layout, Breakpoints and the like) say **No project is open** and cannot be changed.
Without a terminal:

- **Open a project folder** (`≡` › App, the command palette, `Ctrl+Shift+Space , F`; on macOS
  **File › Open Project…**) asks for a folder. A folder with `.rbrowser/config.json`
  opens in rBrowser; any other folder becomes a new project: the wizard's project step opens with
  that folder chosen (with the wizard switched off, the folder opens as a project without a
  config, which its settings write).
- **Set up a new project in a folder** (`≡` › App, the palette, `Ctrl+Shift+Space , B`; on macOS
  **File › New Project…**) opens the wizard's project step.

Both are yours alone: an AI agent over MCP opens a project from the recent ones (`project_open`).

## Basics

Each starts at its default:

- **Theme**: System, Light or Dark (the same as `≡` › App › Theme).
- **Layout**: Canvas (preselected) or Grid - the layout the project starts with. Either choice
  makes a preset over every view the project's start preset (`layouts.default`): an existing
  canvas or grid preset that shows every view, else a new one named `canvas` or `grid` (see
  [Layout presets](layouts#layout-presets)).
- **Sync**: on or off for scrolling, clicks, input, keyboard and hover.

Layout and sync belong to a project: they go into the project set up in the step before, or the
open one; without a project they are off and say why. **Apply & continue** sets them.

## AI agent

The recommended step **AI agent** connects an AI client to rBrowser over MCP, so your agent can
operate the views and change the settings MCP may change; you can skip it. Pick the client -
Claude Code, VS Code / Copilot, Cursor, Claude Desktop, Codex or pi - and either way, or both:
the client's file in the project (no token, safe to check in) or a connection for every project
(the command to copy, or the client's user file, written only after you tick it, with a backup).
Its button switches the MCP server on. The same is in Settings › Automation › MCP (`⌘ , N`).

## Done

A summary of what the setup did and buttons to where each thing lives in the settings.

## A project without a config

When rBrowser starts on a project folder that has no `.rbrowser/config.json`, the status bar says
so once, with **Set up project**, which opens the wizard at the project step. It never says it
again for that folder.

## For teams

**Settings › General › Start › Setup wizard** (`ui.firstRunWizard`, on by default) switched off:
the wizard never opens by itself, the project hint never shows, and the command does nothing -
for a team that rolls out its own setup. The first start then installs the recommended plugins.
MCP can neither open nor answer the wizard.
