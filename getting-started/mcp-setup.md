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

### From WSL (recommended when you develop in WSL)

Use **stdio** and point the client at the Windows program; stdio crosses WSL's interop in both
networking modes, where NAT would hide Windows' `localhost`:

```bash
claude mcp add rbrowser -- /mnt/c/Tools/rBrowser/rbrowser.exe mcp
```

`rbrowser.exe mcp` finds the project as `rbrowser` does (`--project <folder>`, else upwards from
the folder the client runs in; a Linux path is translated to `\\wsl.localhost\<distribution>\...`)
and forwards every message to **that project's running rBrowser**, with the token. Start
rBrowser with the project first: without a running instance `rbrowser mcp` says so and ends with
exit code 3.

### On Windows

Either the same stdio form with the Windows path (`C:\Tools\rBrowser\rbrowser.exe mcp`), or
HTTP straight to the running app:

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
file after you tick it, with a backup). Both use stdio through `rbrowser.exe mcp`, so no token is
written anywhere; without a project in the client's folder it connects to the one running
rBrowser. **Check connection** shows whether a client reached rBrowser.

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

## When it does not work

| Symptom | Cause and fix |
| --- | --- |
| `rbrowser mcp` ends at once with exit code 3 | No running rBrowser for this project, or its MCP server is off: start rBrowser with the project and switch the server on (`⌘ , M`) |
| `rbrowser mcp` names several instances | More than one project is open and none matches the folder: pass `--project` |
| The client was set up from the wrong folder | Pass `--project <folder>` in the client's command line |
| `evaluate` is refused | Switch on **Allow evaluate** yourself |

See also [WSL setup](wsl-setup) and [FAQ and troubleshooting](faq).
