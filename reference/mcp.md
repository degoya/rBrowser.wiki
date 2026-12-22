# MCP server

rBrowser includes a server for the [Model Context Protocol](https://modelcontextprotocol.io), so
AI assistants such as Claude Code can use it. Every MCP tool calls the same command the keyboard
and the toolbar use.

## Views as targets

What sets rBrowser's server apart: **every tool that acts on a page takes `target`** —
`"all"` for every view of the grid, or one view's id. One `navigate` with `target: "all"` loads
the page in every breakpoint and reports each view's final URL; one `screenshot` returns an image
per view. `views_list` names the views.

## Two ways to connect

| Mode | How | When |
| --- | --- | --- |
| **stdio** | `rbrowser-mcp mcp` | The client starts the MCP bridge (on Windows rBrowser's copy in `%LOCALAPPDATA%\rBrowser\mcp-bridge\`, so the program folder stays free; `rbrowser.exe mcp` works too); it forwards to the running rBrowser of the project. Recommended from WSL. Without a running instance it reports an error you can act on. |
| **HTTP** | `http://127.0.0.1:<port>/mcp` with a bearer token | Served by the running app, on this machine only. Port and token are under **Settings › Automation › MCP**. |

```bash
# Claude Code in WSL
claude mcp add rbrowser -- /mnt/c/Users/<you>/AppData/Local/rBrowser/mcp-bridge/rbrowser-mcp.exe mcp
# Claude Code on Windows
claude mcp add --transport http rbrowser http://127.0.0.1:<port>/mcp --header "Authorization: Bearer <token>"
```

The bridge forwards up to eight requests at once, so a long tool call holds up neither `ping` nor
other calls; more wait their turn. A request the client cancels while it waits is dropped; one that
already runs in rBrowser runs to its end.

## The tools

50 tools, grouped as in [MCP tools](mcp-tools):

| Area | Tools |
| --- | --- |
| Views and navigation | `views_list`, `navigate`, `reload` (`mode: "css"` swaps the stylesheets only), `back`, `forward` |
| Page | `snapshot` (accessibility tree), `evaluate` (off unless you allow it) |
| Console, network, errors | `console_logs`, `network_requests`, `errors` |
| Breakpoints, emulation, layout | `view_set_breakpoint`, `emulation_set`, `environment_set`, `layout_set`, `breakpoints_detect`, `breakpoints_apply` |
| Project config | `config_get`, `config_set`, `breakpoint_add`, `breakpoint_update`, `breakpoint_remove` |
| Project and settings | `project_info`, `project_open`, `settings_get`, `settings_set` |
| Interaction and sync | `click`, `type`, `hover`, `press_key`, `scroll`, `sync_set`, `bus_send` |
| Capture and checks | `screenshot`, `checks_run`, `visual_compare`, `visual_baseline_update`, `session_assign`, `session_clear` |
| Engines, CDP, flows, recorder | `engine_restart`, `cdp_endpoint`, `flow_list`, `flow_run`, `recorder_start`, `recorder_stop`, `recorder_export` |
| App | `app_info`, `wsl_info`, `devtools_open`, `diagnostics`, `plugins_list` |

`network_requests` collects from its first call on: the first call answers what came since, so
reload the page after it. With **Settings › Automation › MCP › Collect network requests from the start**
(`mcp.collectNetwork`, off) the requests are collected as soon as the server runs.

Every command of rBrowser is either reachable through one of these tools or listed with the
reason why not (a person's decision, a window layout, ...) at the end of
[MCP tools](mcp-tools). A coverage test keeps it that way. Plugins add tools named
`<prefix>_<tool>` as they arrive; `cookies_copy` and `sitemap_capture` are coming.

Every tool carries MCP's hints - `readOnlyHint`, `destructiveHint`, `idempotentHint`,
`openWorldHint` - so a client can ask before a tool that removes, overwrites or installs
something; they are hints, every check stays in rBrowser. A tool refuses arguments it does not
know. Without `target`, a tool that reads or navigates acts on every view, one that acts in a page
as a person would (input, emulation, zoom, `screenshot`) on the active view.

A refusal answers `{error, code}`, the code dotted like `view.not_found` or `evaluate.disabled`;
until 1.0 a code that had another name before also comes with `legacyCode` (`view_not_found`).

## Prompts and resources

rBrowser's MCP server offers three prompts - **responsive review**, **accessibility triage** and
**bug reproduction** - each taking an optional URL and breakpoint ids. Its read-only resources
`rbrowser://views`, `rbrowser://findings/latest`, `rbrowser://screenshots/latest` and
`rbrowser://config` show the current state without a tool call; a screenshot's image is sent only
when its own URI is read. Both use the same token and answer limit as the tools, and the config
resource leaves out every protected key. **Offer prompts** (`mcp.prompts`) and **Offer resources**
(`mcp.resources`), both on, are in Settings › Automation › MCP.

## What an agent sees

Everything a tool answers goes to the agent and, with it, to **the agent's model provider** -
the company that runs the model, under its terms, often outside your country. That includes page
text and snapshots, console messages, network requests, page errors, findings, screenshots and
the project config (protected keys left out). rBrowser masks tokens and secret headers, but it
cannot tell a customer's name on a page from test data. **Work with test data** while an agent is
connected, and keep these switches under **Settings › Security & Privacy** and **Settings ›
Automation › MCP** as narrow as the task allows:

| Setting | Default | What an agent gets with it |
| --- | --- | --- |
| **MCP server** (`mcp.enabled`) | off | Any tool at all |
| **Allow evaluate** (`mcp.allowEvaluate`) | off | Any value a page script can read, with `evaluate` |
| **Allow MCP scripts** (`mcp.scripts.enabled`) | off | Many tool calls in one run, and in a trusted project its saved scripts as tools ([MCP code mode](mcp-code-mode)) |
| **Collect network requests from the start** (`mcp.collectNetwork`) | off | The requests made before it first asked |
| **Offer resources** (`mcp.resources`) | on | The latest findings, screenshots and the config without a tool call |

More on what rBrowser keeps and what leaves your computer: [Data protection notes](data-protection),
[Network connections](network-connections).

## What an agent cannot do

- Trust a project, or install, enable or trust a plugin.
- Change protected settings: workspace trust, plugins, MCP itself, network overrides, paths
  such as the screenshot or recorder folder, and the log level.
- Run `evaluate` when it is switched off under **Settings › Security & Privacy** - nor
  `livecss_set`, since CSS can read page data out.
- Open a page other than `http:`, `https:` or a `file:` inside the project: `navigate`,
  `checks_run`'s `url`, `breakpoints_detect`'s `urls` and `compare_engines`'s `url` refuse a
  `file:` URL outside the project, one with a `..` step or reached through a link, and `data:`,
  `javascript:` or the browser's own pages. The address bar and the command line keep the wider
  list: a person chose those. A recorder step an agent adds, updates or plays is held to the
  same rule.
- Run a command only a person runs. Every command the [MCP tools](mcp-tools) list as
  omitted for a reason other than a display or UI one (`ui-only`, `display`) is refused, and so
  are `update.install`, `project.open` and `project.new`, whatever their entry says; the answer
  names the command and the reason: `<id> is a person's, MCP cannot run it: <reason>`.
- Run rBrowser's shortcuts with the keys it presses in a view (`press_key`): they reach the page
  only. It may change the shortcut of a display or UI command, never of a command
  only a person runs.
- Read or set Basic auth credentials or a login state ([Sessions and environments](sessions-and-environments#basic-auth)).
- Get the CDP endpoint's token without being authenticated.

Many calls in one, under the same limits: [MCP code mode](mcp-code-mode) (`script_run`, off
by default; `script_tools` finds the tools a script needs, and a trusted project's saved scripts
`.rbrowser/scripts/<name>.js` are tools `script_<name>`). `script_tools({ saved: true })` says
which saved scripts are offered and why one is not, as the list in **Settings › Security &
Privacy** does.
