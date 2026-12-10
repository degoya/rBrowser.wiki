# About and licences

**Settings › About** is the last category of the [settings window](settings-window). Open it with
`⌘ , A` (**About rBrowser**, also in the command palette); `⌘` is the leader
`Ctrl+Shift+Space`. It has two tabs, **About** and **Licences**.

## About

The tab shows what you need for a bug report:

- **rBrowser**: version, commit, build date and platform. The logo follows the light or dark
  theme.
- **Engines**: CEF and Chromium (the runtime in the package), Firefox, WebKit (Playwright) and
  Node. Firefox shows the version and path of the Firefox rBrowser starts: your path in
  **Settings › Engines** when set, else the first installation found. With none (or a set path
  that is gone) it reads *not found* and links to **Settings › Engines**. WebKit and Node read
  *not installed* or *not detected* until rBrowser detects them.
- **API versions**: the plugin API (`rbrowser:plugin@…`), the MCP protocol and the config schema.
- **Folders**: where your settings and trust decisions, the browser profiles and the logs live.
- **Links**: source code, the handbook (this wiki) and the changelog on GitHub; **Open in
  browser** opens one in an rBrowser view, **Copy address** copies it.
- **Author and licence**: Alexander Herling / DEGOYA.digital, GPL-3.0-or-later, and thanks to
  the open-source projects rBrowser is built on.
- **Updates**: how this installation updates itself - it looks for an update at every start, only
  when you ask (**Settings › General › Updates › Check now**), updates are switched off, or the
  build carries no self-update. See [Updates](updates).

### The version in the title bar

The main window's title, in the title bar and the taskbar, names the build that runs:
`<project> - rBrowser <version> - made with ❤ by Alexander Herling / DEGOYA.digital`, without
the project part while no project is open. Two settings under **Settings › General ›
Appearance** switch the parts off, at once:

| Setting | Default | What it does |
| --- | --- | --- |
| **Version in the title bar** (`ui.titleBar.showVersion`) | on | The version after *rBrowser*, as About shows it |
| **Credit in the title bar** (`ui.titleBar.showCredit`) | on | The credit line at the end of the title |

The other windows - Firefox and WebKit views, the settings window, the engine comparison - keep
their own titles.

### Copy version info

**Copy version info** puts a block like this on the clipboard, one line for rBrowser and one per
engine and API:

```text
rBrowser 0.1.0 (commit <commit>, built <build time>, windows x86_64)
CEF: <version>
Chromium: <version>
Firefox: not found
WebKit (Playwright): not installed
Node: not detected
Plugin API: rbrowser:plugin@0.1.0
MCP protocol: <version>
Config schema: <version>
```

Paste it into every bug report. It holds no folder paths, so it names nothing of your machine
beyond the platform. See [FAQ: reporting a bug](faq#reporting-a-bug).

### Save diagnostics

**Save diagnostics…** writes the ZIP a bug report needs - the logs, the versions, the config with
its secrets masked, the newest crash dumps and `processes.json`, rBrowser's processes running
from the program folder by role (window, renderer, GPU, sidecar, MCP bridge and the others) with
their ids and programs, no command lines. The Save dialog asks where, with
`rbrowser-diagnostics-<date>-<time>.zip` on the Desktop proposed; the line below the button then
names the path with **Show in folder**. Nothing is sent anywhere. The same button is in
**Settings › Advanced › Diagnostics**, and the command **Create diagnostics ZIP** (`⌘ , D`) does
the same.

### Timing counters

rBrowser measures its own hot paths while it runs: the sync's wait and replay per engine, the
loads it gives the views, plugin calls, the shell's queries and the start-up time to the first
view's first load. A Firefox view's replay is counted per event kind (`firefox.replay.click`,
`.hover`, `.wheel`, `.key`, `.scroll`, `.form`, `.focus`) and per step
(`firefox.replay.step.prologue` in the page, `firefox.replay.step.actions` in Firefox's input).
`mcp.toolsRevision` times the MCP server's rebuild of its tool list, which runs only when the
plugin tools change, so its count says how often that was. `plugin.emitDropped` counts the
page-script messages to plugin panels dropped over their
[rate limit](plugins#when-a-plugin-misbehaves), with no time.
**Show the timing counters** (`⌘ D B`, MCP `app_perf`) names the p95 of the
sync, the shell, the plugins and the start-up; the diagnostics ZIP carries all of them as
`perf.json`. **Settings › Advanced › Diagnostics › Timing counters** (`performance.counters`, on)
switches the measuring off; nothing leaves the machine.

## Licences

rBrowser is free software under **GPL-3.0-or-later**; the plugin SDK templates, the WIT contract
and the SDK's CI workflow are under **MIT**. Plugins run in rBrowser's process, and rBrowser's
licence grants no additional permission for them: check that a plugin's licence is compatible
with the GPL. The package's `NOTICE` names the exact CEF and Chromium versions and carries a
written offer of their LGPL source code.

The tab lists every component rBrowser ships, each with its version and licence:

- the **bundled binaries** - CEF and Chromium, the Node runtime, Playwright (`playwright-core`,
  Apache-2.0), and the ones fetched on demand or planned, marked as such;
- the **Rust crates** of the app and its bundled plugins;
- the **npm packages** of the interface.

Type into **Filter by name or licence** to narrow it: `MPL` shows, for example, axe-core. The
list is generated from the lock files when rBrowser is built, and a test fails when a component
has no licence. The full licence texts, with the copyright lines of every Rust crate and npm
package the package ships, are in `THIRD-PARTY-LICENSES.txt`; `NOTICE` and the `licenses\` folder
of the package carry the rest. Below the list, the tab shows rBrowser's copyright and that it comes
without any warranty.

## For AI agents

The same facts, without the licence texts, are the MCP tool `app_info`.
