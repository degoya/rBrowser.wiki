# MCP code mode

Code mode bundles many tool calls into one. An agent sends a short script to `script_run`; the
script calls rBrowser's MCP tools as `rb.*`, and only its return value comes back - fewer round
trips and less context for every MCP client.

## Switch it on

Code mode is off by default. Switch it on under **Settings › Security & Privacy › Evaluate ›
Allow MCP scripts** (`mcp.scripts.enabled`, or `Ctrl+Shift+Space X J`). The command **MCP code
mode settings** (command palette, or the main menu under **App › MCP**) opens that setting;
rBrowser itself has no script editor.

## Write a script

`script_run` takes `code` (the body of an `async` function) and optional `args` (JSON):

```js
await rb.navigate({ target: "all", url: args.url });
const views = await rb.evaluate({
  target: "all",
  expression: "document.documentElement.scrollWidth > innerWidth",
});
return views.filter((v) => v.value).map((v) => v.breakpoint);
```

Every core tool is `rb.<name>`, every plugin tool `rb.<prefix>_<tool>`. The script also gets
`target` - `script_run`'s own `target` argument (`"all"` by default, a view id or a breakpoint
id) - to pass on. The answer holds `result`, `calls` (the number of inner calls), `durationMs` and
`logs` (`console.log`).

### Find the tools a script needs

`script_run`'s description names the signatures of the tools a script uses most - `views_list`,
`navigate`, `reload`, `click`, `type`, `scroll`, `evaluate`, `snapshot`, `screenshot`,
`console_logs`, `errors` and `network_requests` - and keeps every other one out, so the tool list
an agent reads at every turn stays short. For the rest, `script_tools` searches:

```json
{ "query": "cookies" }
```

It answers the matching tools, best first, at most 20: each one's `name`, its `rb.*`
`signature`, the first sentence of its description and its `params` with their types (an
optional one's name ends in `?`); `more` says how many matched beyond the 20. `names` gives tools
by their exact names, ahead of the search; a name that is no tool a script can call comes back
in `unknown`. Every tool of the session counts, the plugins' included - not `script_run` and not
the [saved scripts](#saved-scripts). A script can search too, as `rb.script_tools({ query })`;
that is an inner call like any other.

### Calls at once

`rb.*` calls a script starts without an `await` between them run at the same time - at most 8
at once, the rest wait for a free slot:

```js
const [logs, errors, requests] = await Promise.all([
  rb.console_logs({ target, level: "error" }),
  rb.errors({ target }),
  rb.network_requests({ target, failedOnly: true }),
]);
return { logs, errors, requests };
```

The answers come back in the order of the calls, not in the order they finish, and every call
counts towards `mcp.scripts.maxCalls`.

## What a script can do

Exactly what the same calls could do one by one: every `rb.*` call passes the guards of a direct
MCP call (`mcp.allowEvaluate`, workspace trust for flows, protected settings), and each counts as
a request of the MCP server. A script has no `fetch`, `require`, `import`, timers, file system,
network or environment; `script_run` cannot call itself. It runs in a fresh WebAssembly sandbox
per run.

| Setting | Default | Limit |
| --- | --- | --- |
| `mcp.scripts.timeoutMs` | 30000 | the run, tool calls included |
| `mcp.scripts.maxCalls` | 200 | inner `rb.*` calls per run |
| `mcp.scripts.maxResultBytes` | 65536 | the answer; longer is cut with a note |

A failing inner call throws in the script (`err.code`, `err.tool`, and until 1.0 `err.legacyCode`
for a code that had another name before); an uncaught error comes back with its name, code and
line. Arguments that are no JSON object - a function or a Symbol among them - are refused at the
call as `args.invalid` (`legacyCode` `invalid_arguments`), which the script can catch; the
refusal names the tool and the script's line. A tool name of anything but lower-case letters,
digits and `_`, or longer than 128 characters, is refused as `tool.not_found`. Codes: `script.disabled`, `script.syntax`, `script.timeout`,
`script.call_limit`, `script.recursion`, `script.memory`, `script.stack`, `script.error`.

### See what a run did

Each run is one entry: the tool (`script_run` or `script_<name>`), its duration and outcome
(`ok` or the failure's code), and below it the inner calls, each with its tool, duration and
outcome - the first 50 by name, the rest counted. A run refused before it started (code mode
off, arguments not taken, a saved script untrusted or not there) is an entry too, with its code
and no calls. The entries name no arguments, answers or messages, which may hold page text or
secrets.

- **Check connection** in **Settings › Automation › MCP** shows **Recent script runs**: the last
  20 runs since rBrowser started, newest first, each with its tool, **OK** or **Failed** with the
  code, the duration, how long ago and how many inner calls. Open a run to see its inner calls.
- The log (`rbrowser.log`) has the same entry for every run.

## Saved scripts

A script that proved itself can stay in the project as a tool of its own: a file
`.rbrowser/scripts/<name>.js` is offered to every MCP client as the tool `script_<name>`. The
folder is checked in, so the team shares the scripts as it shares the breakpoints.

The file begins with its **head**, a block comment holding one JSON object; the rest is the body
of an `async` function, as in `script_run`, with the tool's arguments as `args` and its `target`
as `target`:

```js
/* {
  "description": "Navigates every view to url and answers the breakpoints with horizontal overflow.",
  "params": {
    "type": "object",
    "properties": { "url": { "type": "string" } },
    "required": ["url"]
  },
  "readOnly": true
} */
await rb.navigate({ target, url: args.url });
const views = await rb.evaluate({
  target,
  expression: "document.documentElement.scrollWidth > innerWidth",
});
return views.filter((v) => v.value).map((v) => v.breakpoint);
```

Saved as `.rbrowser/scripts/overflow_check.js`, this is the tool `script_overflow_check` with the
argument `url` and, like every saved script, `target`.

| Field | | What it holds |
| --- | --- | --- |
| `description` | required | What the tool does, as the tool list says it (at most 1024 characters); the tool's description adds the file's path |
| `params` | required | The JSON schema of the arguments, of `"type": "object"` (at most 16 KiB); no property `target`, which every saved script takes already |
| `readOnly` | optional | `true` marks the tool as one that only reads (`readOnlyHint`) |

No other field is taken. A call is checked against `params` for what it says plainly - every
`required` argument there and, with `"additionalProperties": false`, no other (`args.invalid`
otherwise); the script checks the rest itself.

**Names.** The file name without `.js` is the name: lower-case letters, digits and `_`, 1 to 48
characters. A file with another name is no saved script. A name whose `script_<name>` or whose
bare name is already a core or plugin tool (`navigate.js`) is not offered, so an agent never
mistakes one for the other. At most 100 scripts are read, each at most 64 KiB.

**A run is a `script_run`.** A saved script runs in the same sandbox, under the same limits and
guards and with the same failure codes; a failure's line is the file's, the head counted. It
cannot call `script_run` or another saved script (`script.recursion`).

### When they are offered

A saved script is code from the project, so it is offered only when both hold:

- code mode is on (`mcp.scripts.enabled`), and
- the project is a [trusted workspace](workspace-trust) - trusted as its files are now,
  decided from the files each time rBrowser reads the folder. A pull that adds or changes a script
  takes the saved scripts out of the tool list until a person trusts the workspace again; then
  they come back, without a restart.

Otherwise they are missing from the tool list, and a call by name answers `script.disabled` or
`scripts.untrusted`. MCP can never grant trust. Every call reads the file again and checks the
trust from the project's files before and after reading it, so a run always runs what was
trusted.

A file that is not a valid saved script - no head, a head that is not JSON or lacks a field, a
syntax error in the body, too long, a name that is taken - is not offered; the log and the list
below name the file and the reason.

### See which scripts are offered

With a project open, **Settings › Security & Privacy › Evaluate** lists the saved scripts under
**Saved scripts folder**: each file with its state as a badge.

| State | Meaning |
| --- | --- |
| **Offered** | Listed as `script_<name>` |
| **Off** | Code mode is off (`mcp.scripts.enabled`) |
| **Not trusted** | The workspace is not trusted |
| **Invalid** | The file is no valid saved script; the reason is written below it |
| **Name taken** | A core or plugin tool has the name already; the tool is named, rename the file |

The list follows the folder by itself while the page is open: a file added or deleted shows
within a second or two. With code mode off it says so, with a link to the setting; in an
untrusted workspace a **Show workspace trust** button opens the trust dialog, where only a
person decides. A folder outside `.rbrowser/scripts` is named instead of a list. **Open MCP
scripts folder** below the list opens the folder.

An agent asks for the same list with `script_tools`:

```json
{ "saved": true }
```

Beside the search's answer comes `saved`: `enabled`, `trusted` and `scripts`, each with its
`name`, `path` (relative to the project) and `state` - `offered`, `disabled`, `untrusted`,
`invalid` with its `reason`, or `conflict` with the `tool` that has the name. So an agent learns
why its `script_<name>` is missing. Neither the list nor the answer carries a script's
description or schema; in a workspace nobody trusted not even an invalid file's reason, which
the list shows once the workspace is trusted. A reason is cut at 240 characters.

**Changes need no restart.** rBrowser looks at the folder and the trust decisions at most once a
second while a client asks; a new, changed or deleted file, or trust given or revoked, changes
the tool list, and the client gets `notifications/tools/list_changed`.

**The folder.** **Settings › Security & Privacy › Evaluate › Saved scripts folder**
(`mcp.scripts.dir`, default `.rbrowser/scripts`) takes `.rbrowser/scripts` or a folder inside
it, the folder workspace trust covers; a folder elsewhere, or reached through a link, is refused
with `scripts.bad_dir`. **Open MCP scripts folder** (`Ctrl+Shift+Space X Y`, also in the main
menu under **App › MCP**) opens it in the file manager. It creates `.rbrowser/scripts` when that
is missing, but never a folder inside it: workspace trust counts such a folder, so a new one asks
for trust again. For a configured folder that is not there the command says "The folder
*folder* is not there. Create it in the project yourself" - create it, then trust the workspace
again.

| Code | When |
| --- | --- |
| `scripts.untrusted` | The project is not trusted in its current form |
| `scripts.not_found` | The script's file is not there |
| `scripts.invalid` | The file is no valid saved script now; the message says why |
| `scripts.bad_dir` | `mcp.scripts.dir` is outside `.rbrowser/scripts` or runs through a link |
| `args.invalid` | A required argument is missing, one is not taken, or `target` is not `"all"`, a view id or a breakpoint id |

## Programmatic tool calling with the Messages API

For your own program on the Claude Messages API, `rbrowser.com mcp tools --format anthropic
--allowed-caller code_execution_20260120 > tools.json` writes rBrowser's tools as tool
definitions with `allowed_callers`. Send them with the code execution tool
(`{ "type": "code_execution_20260120", "name": "code_execution" }`) to a model that supports
programmatic tool calling. In your loop, forward each `tool_use` block's `name` and `input` to
rBrowser over MCP (`tools/call`) and answer with a user message that holds only `tool_result`
blocks; pass the `container` id from the response back on that request (the API requires it while
a call is pending). rBrowser itself calls no external API. See Anthropic's documentation on
programmatic tool calling for the details.
