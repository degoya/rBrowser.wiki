# MCP code mode

Code mode bundles many tool calls into one. An agent sends a short script to `script_run`; the
script calls rBrowser's MCP tools as `rb.*`, and only its return value comes back - fewer round
trips and less context for every MCP client.

## Switch it on

Code mode is off by default. Switch it on under **Settings › Security & Privacy › Evaluate ›
Allow MCP scripts** (`mcp.scripts.enabled`, or `Ctrl+Shift+Space X J`). The command palette
entry **Run MCP script** opens that setting; rBrowser itself has no script editor.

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

Every core tool is `rb.<name>`, every plugin tool `rb.<prefix>_<tool>`; the tool's description
lists all signatures. The answer holds `result`, `calls` (the number of inner calls),
`durationMs` and `logs` (`console.log`).

## What a script can do

Exactly what the same calls could do one by one: every `rb.*` call passes the guards of a direct
MCP call (`mcp.allowEvaluate`, workspace trust for flows, protected settings), and each appears in
the MCP activity log. A script has no `fetch`, `require`, `import`, timers, file system, network
or environment; `script_run` cannot call itself. It runs in a fresh WebAssembly sandbox per run.

| Setting | Default | Limit |
| --- | --- | --- |
| `mcp.scripts.timeoutMs` | 30000 | the run, tool calls included |
| `mcp.scripts.maxCalls` | 200 | inner `rb.*` calls per run |
| `mcp.scripts.maxResultBytes` | 65536 | the answer; longer is cut with a note |

A failing inner call throws in the script (`err.code`, `err.tool`, and until 1.0 `err.legacyCode`
for a code that had another name before); an uncaught error comes back with its name, code and
line. Codes: `script.disabled`, `script.syntax`, `script.timeout`,
`script.call_limit`, `script.recursion`, `script.memory`, `script.error`.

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
