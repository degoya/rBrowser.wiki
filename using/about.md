# About and licences

**Settings › About** is the last category of the [settings window](settings-window). Open it with
`⌘ , A` (**About rBrowser**, also in the command palette); `⌘` is the leader
`Ctrl+Shift+Space`. It has two tabs, **About** and **Licences**.

## About

The tab shows what you need for a bug report:

- **rBrowser**: version, commit, build date and platform. The logo follows the light or dark
  theme.
- **Engines**: CEF and Chromium (the runtime in the package), Firefox, WebKit (Playwright) and
  Node. Engines rBrowser does not detect yet read *not found*, *not installed* or *not detected*;
  *not found* for Firefox links to **Settings › Engines**. Detection of Firefox, WebKit and Node
  arrives with their engines *(planned, 0.4)*.
- **API versions**: the plugin API (`rbrowser:plugin@…`), the MCP protocol and the config schema.
- **Folders**: where your settings and trust decisions, the browser profiles and the logs live.
- **Links**: source code, the handbook (this wiki) and the changelog on GitHub; **Open in
  browser** opens one in an rBrowser view, **Copy address** copies it.
- **Author and licence**: Alexander Herling / DEGOYA.digital, GPL-3.0-or-later, and thanks to
  the open-source projects rBrowser is built on.
- **Updates**: *Updates are disabled in this build.* rBrowser does not update itself yet; install
  the newest package instead.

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
its secrets masked and the newest crash dumps. The Save dialog asks where, with
`rbrowser-diagnostics-<date>-<time>.zip` on the Desktop proposed; the line below the button then
names the path with **Show in folder**. Nothing is sent anywhere. The same button is in
**Settings › Advanced › Diagnostics**, and the command **Create diagnostics ZIP** (`⌘ , D`) does
the same.

## Licences

rBrowser is free software under **GPL-3.0-or-later**; the plugin SDK templates, the WIT contract
and the SDK's CI workflow are under **MIT**, so a plugin may use any licence.

The tab lists every component rBrowser ships, each with its version and licence:

- the **bundled binaries** - CEF and Chromium, the Node runtime, Playwright (`playwright-core`,
  Apache-2.0), and the ones fetched on demand or planned, marked as such;
- the **Rust crates** of the app and its bundled plugins;
- the **npm packages** of the interface.

Type into **Filter by name or licence** to narrow it: `MPL` shows, for example, axe-core. The
list is generated from the lock files when rBrowser is built, and a test fails when a component
has no licence. The full licence texts are in the `NOTICE` file and the `licenses\` folder of the
package.

## For AI agents

The same facts, without the licence texts, are the MCP tool `app_info`.
