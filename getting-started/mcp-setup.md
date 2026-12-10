# Set up MCP

rBrowser has a built-in server for the [Model Context Protocol](https://modelcontextprotocol.io),
so an AI assistant such as Claude Code can open pages, click, type, take screenshots and read the
console - in every breakpoint at once. This page gets it running; what the tools do is in
[MCP server](mcp) and, tool by tool, in [MCP tools](mcp-tools).

## 1. Switch the server on

The server is **off** until you switch it on: **Settings › Automation › MCP › MCP server**
(`mcp.enabled`), or `⌘ , M`. It listens on `127.0.0.1` only, on a free port at every start unless
you set **Port** (`mcp.port`). Every request needs a token that rBrowser makes and keeps in its
local data folder; nothing on the network can reach the server.

An agent cannot switch the server on, change its port or read the token: these settings are
protected from MCP.

## 2. Add rBrowser to your client

`⌘ , C` (**Show the Claude Code line for MCP**) shows the exact line for this machine; so do
the icon button under the **MCP server** switch in **Settings › Automation** (disabled while the
server is off) and ≡ › App › MCP. The two forms:

### The MCP bridge `rbrowser-mcp`

A stdio client starts **`rbrowser-mcp`**, a small bridge that ships in every package beside
`rbrowser.exe`. It carries no browser engine. On Windows rBrowser copies it at every start to
`%LOCALAPPDATA%\rBrowser\mcp-bridge\rbrowser-mcp.exe` (`data\local\mcp-bridge\` in
[portable mode](installation#portable-mode)), and that copy is what you
register, so a connected client never runs anything from the program folder. On Linux and macOS
the bridge beside the program is registered. Start rBrowser once after you install or unpack it,
so the copy exists.

`rbrowser.exe mcp` (and `rbrowser.com mcp`) does the same forwarding and keeps working, but it
runs from the program folder and holds it for the client's whole session.

### From WSL (recommended when you develop in WSL)

Use **stdio** and point the client at the bridge's copy on Windows; stdio crosses WSL's interop
in both networking modes, where NAT would hide Windows' `localhost`:

```bash
claude mcp add rbrowser -- /mnt/c/Users/<you>/AppData/Local/rBrowser/mcp-bridge/rbrowser-mcp.exe mcp
```

`rbrowser-mcp mcp` finds the project as `rbrowser` does (`--project <folder>`, else upwards from
the folder the client runs in; a Linux path is translated to `\\wsl.localhost\<distribution>\...`)
and forwards every message to **that project's running rBrowser**, with the token. Start
rBrowser with the project first: without a running instance the bridge says so and ends with
exit code 3, unless **Start rBrowser for MCP clients** (`mcp.stdioAutoStart`) starts it.

### On Windows

Either the same stdio form with the Windows path
(`%LOCALAPPDATA%\rBrowser\mcp-bridge\rbrowser-mcp.exe mcp`), or HTTP straight to the running
app:

```bash
claude mcp add --transport http rbrowser http://127.0.0.1:<port>/mcp --header "Authorization: Bearer <token>"
```

Port and token for this line come from `⌘ , C`; with **Port** empty the port changes at every
start, so the stdio form is simpler.

### From the setup wizard or the settings

The setup wizard's **AI agent** step and **Settings › Automation › MCP** (`⌘ , N`) do both for
you, per client - Claude Code, VS Code / Copilot, Cursor, Claude Desktop, Codex and pi: the
client's file in the project (`.mcp.json`, `.cursor/mcp.json`, `.codex/config.toml`,
`.pi/mcp.json`) and the connection for every project (the command to copy, or the client's user
file after you tick it, with a backup). Both use stdio through the bridge `rbrowser-mcp mcp` (its
copy outside the program folder on Windows), so no token is written anywhere; without a project
in the client's folder it connects to the one running rBrowser. **Check connection** shows whether a client reached rBrowser,
and below it the last runs of [MCP code mode](mcp-code-mode#see-what-a-run-did).

## 3. Try it

Ask your assistant to "list the rBrowser views" (`views_list`), then to "open
`http://localhost:5173/` in all views" (`navigate` with `target: "all"`): it gets the final URL
of every view back. A `screenshot` with `target: "all"` returns one image per view.

## What an agent may do

| Setting (**Settings › Automation › MCP**, **Security & Privacy**) | Default | What it allows |
| --- | --- | --- |
| **Allow evaluate** (`mcp.allowEvaluate`) | off | Running JavaScript in the pages with `evaluate` |
| **Navigation wait** (`mcp.navigationTimeoutMs`) | 15 s | How long a tool waits for each view |
| **Console messages / Network requests / Page errors kept** | 500 / 500 / 200 | The buffers behind `console_logs`, `network_requests`, `errors` (headers and bodies are never kept) |
| **Largest answer** (`mcp.maxAnswerBytes`) | 256 KiB | The cut-off for `evaluate` and `snapshot` |

All of them are user settings that MCP cannot change. An agent never trusts a project, installs
or trusts a plugin, opens other than `http`/`https` addresses (a `file:` URL only inside the
project) or reads a secret: tokens and masked headers are never in an answer.

**What the agent reads leaves your computer.** Page text, console messages, network requests,
screenshots and findings go to the agent and on to its model provider. Use test data and test
accounts while an agent is connected, and switch on **Allow evaluate** and **Allow MCP scripts**
(`mcp.scripts.enabled`, **Settings › Security & Privacy**) only for the task that needs them. See
[What an agent sees](mcp#what-an-agent-sees).

## While a client is connected

A stdio client keeps its bridge running for its whole session, also while no rBrowser window is
open, so it finds a rBrowser you start later without a restart of the client. The bridge ends
with its client.

On Windows the bridge's copy runs outside the program folder, so you can close rBrowser and
[update](updates) it or replace its folder by hand
([Installation](installation#install)) while Claude Code or another client stays
connected; the client finds the new rBrowser once it runs. When the new version brings a new
bridge while the old copy still runs, rBrowser moves the running copy aside within
`mcp-bridge\` and removes it at a later start; the client's entry stays valid.

A client registered with `rbrowser.exe mcp` (or `rbrowser.com mcp`) runs it from the program
folder and holds that folder while it runs: end that client's sessions before you replace the
folder, or register the bridge instead (step 2). An [update](updates) that cannot switch
names what still runs from the folder, and the [diagnostics ZIP](about#save-diagnostics)
lists it in `processes.json`.

## When it does not work

| Symptom | Cause and fix |
| --- | --- |
| The bridge ends at once with exit code 3 | No running rBrowser for this project, or its MCP server is off: start rBrowser with the project and switch the server on (`⌘ , M`) |
| The bridge names several instances | More than one project is open and none matches the folder: pass `--project` |
| The client was set up from the wrong folder | Pass `--project <folder>` in the client's command line |
| An HTTP client gets `401 Unauthorized` | Its token is missing or not the current one: copy port and token again from `⌘ , C`, or register the stdio bridge, which needs no token |
| `evaluate` is refused | Switch on **Allow evaluate** yourself |

See also [WSL setup](wsl-setup) and [FAQ and troubleshooting](faq).
