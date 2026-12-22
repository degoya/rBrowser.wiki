# API client

The **API client** panel (`⌘ P 4`) builds HTTP requests, sends them from rBrowser itself - no
CORS, the phases timed (DNS, connection, TLS, first byte, total) - and shows the answer: a JSON
tree with search and JSONPath, headers and cookies. It comes with the first-party plugin
`api-client`.

## The panel

The open request's **header** stands above its tabs: method, URL and **Send**; below them the
title, the collection (a pick list), **Save**, **Save as new**, **Delete**, **Copy as code** with
its language and **Benchmark**. The tabs below it - Parameters, Headers, Body, Auth, Checks,
Options - can be as tall as they need: switching tabs moves nothing in the header. The result of
Copy as code and of a benchmark shows under the tabs. Opening another or a new request over
unsaved changes asks first: **Replace** drops them, **Keep mine** leaves the editor as it is.

The side column has the **Environment** pick list at the top, always there (*No environment*
while `.rbrowser/api/http-client.env.json` has none), and four tabs under it, each an icon
that names itself on hover:

| Tab | What it holds |
| --- | --- |
| **Requests** | The collections and their requests as a tree, with the context menu ([below](#collections-and-the-context-menu)) |
| **Variables** | The environments and their values ([below](#variables)) |
| **Import** | Import a collection ([below](#import)) |
| **Export** | Export a collection or every request ([below](#copy-as-code-and-export)) |

Each variable the open request uses stands as a badge under the header. Hover it (or focus it)
for its value in the chosen environment; a private value is named private and never shown, and a
name without a value in that environment is marked red.

A text of the panel that names a setting ("Settings > Network > API client") has **Open the
setting** beside it, which opens the settings window at that key - the benchmark's hint, the hosts
you allow. A text that names the private values ("API client › Variables") has **Open Variables**,
which shows the [Variables](#variables) tab: the private values are no setting of the settings
window. From elsewhere - the network panel's *no value yet* (**Open API client › Variables**), the
status bar's *The private values (API client › Variables) do not read* - the link opens this panel
at the Variables tab.

## Requests as files

Every request is a `.http` file under `.rbrowser/api/`, one request per file, in the form the VS
Code REST Client and the JetBrains HTTP Client run as they are; what they do not know is kept in
`# @rb-*` comment lines. Variables (`{{baseUrl}}`, `{{name}}`) come from
`.rbrowser/api/http-client.env.json`, which follows the views' environment. Secrets belong in the
private values (the [Variables](#variables) tab's private rows, or **Set value** of a
`$secret`) or in `RB_SECRET_*` environment variables - never in a checked-in
file; every answer, history entry, report and export masks them.

## Collections and the context menu

A **collection** is a folder below `.rbrowser/api/`, up to four levels deep. Right-click a request
or a collection in the Requests tab - or select it and press the menu key or **Shift+F10**; a
click on a collection opens its menu too:

| On | Entries |
| --- | --- |
| A request | **Open**, **Duplicate**, **Rename**, **Move to a collection**, **Delete** |
| A collection | **New request here**, **New collection**, **Rename**, **Duplicate**, **Export**, **Delete** |
| The top of the tree | **New request here**, **New collection** |

**Delete** asks first, in the column; a collection's question names how many requests go with it.
Renaming a request changes its title; its file name stays. A name that is already there is
refused, and so is a move that would put a collection's subfolders deeper than four levels.
**New request here** opens an empty editor with that collection chosen. The menu does not block
the rest of the panel while it is open.

**The same actions as commands.** Each entry is also a command - in the
[command palette](command-palette) and on a shortcut of the plugins group (`⌘ X`): **Open**
`⌘ X Enter`, **Duplicate** `⌘ X 2`, **Rename** `⌘ X F2`, **Move** `⌘ X Right`, **Delete**
`⌘ X Delete`, **New request** `⌘ X Insert`, **New collection** `⌘ X 0`, **Export** `⌘ X Down`. A
command opens the panel and acts on the tree's current row: the one focused or right-clicked
last, else the request open in the editor. On a request, **New request**, **New collection**
and **Export** take its collection. An action the row's menu does not offer (a collection
opened or moved) is refused with a warning that names it, and **Delete** still asks first. Every
shortcut can be changed in Settings › Keyboard Shortcuts; the full list is in
[Keyboard shortcuts](keyboard-shortcuts#plugins-x).

These actions are the panel's alone: they have no MCP tool, and MCP neither changes nor deletes
a collection.

## Variables

The **Variables** tab edits `.rbrowser/api/http-client.env.json`: **$shared** (values every
environment has) and each environment as a table of name and value. A new environment is its
name and **Create**, or one click on an environment of the project that the file does not have yet;
**Rename** (the pencil) takes a new name and **OK**; **Remove** takes it out. Numbers and true/false stay what they are in the file.

A row marked **Private** goes to the private values of this machine (`api-client.secrets` in
`config.local.json`), never into the checked-in file; a private row that holds a value shows
*Kept privately - type to replace*. Renaming an environment takes its private values along, and
two environments can swap names in one save. A rename onto the name of an environment that keeps
private values is refused (*already there*): remove that environment and save first, or choose
another name. One save can remove an environment and give its name to another.

Unsaved edits stay in the tab until you save them; **Read again** asks before it replaces them.
When the file changed on disk since the tab read it, a save is refused; **Read again**, then make
your change. When the file cannot be written, the private values are put back as they were, so the
two never disagree.

## Secrets: `{{$secret name}}`

`{{$secret name}}` takes its value from, in this order:

1. the private values of the chosen environment,
2. the private values of `$shared`,
3. the environment variable `RB_SECRET_<NAME>` (the name in capitals).

When a request uses a `$secret` without a value, the panel says so before you send (*No value
yet: ...*) with **Set value**: type the value, choose **For** *environment* or **For every
environment**, and it is kept in the private values at once - the next send uses it, no restart.
The badge of a `$secret` says whether it has a value; its value is never shown.

## Hosts you allow

A send, a collection run or a benchmark to a new host asks *Allow {host} for this project?* and
runs again after **Allow**; only that click in rBrowser's own API client panel allows a host - MCP
cannot, and neither can another plugin's panel. The hosts you allowed are kept per project and can be removed
in Settings › Network › API client. A redirect to another host needs that host allowed as well, and
credentials do not follow a redirect to another origin.

## Import

The **Import** tab reads Postman, Insomnia (JSON or YAML), Thunder Client, Bruno folders,
HTTPie, `.http` files, OpenAPI/Swagger, HAR or a pasted curl command into
`.rbrowser/api/<folder>/` without overwriting anything. A preview shows what will be written and a
report of what was taken, what rBrowser does not run (scripts, tests, some auth kinds) and what was
left out. Tokens, passwords and cookies become `{{$secret name}}` placeholders. A HAR file's
requests are grouped into one folder per host, the host written in lower case.

## From the network panel

The requests the page made come in from the [network panel](network-panel#into-the-api-client):
**Open in API client** (`⌘ D G`, also in the Endpoints tab for an endpoint's newest request)
puts the selected request into the editor as an unsaved draft - method, URL, headers and body, the
folder after the host; **Save as request** and **Save shown as requests** (`⌘ D K`) save them below
`.rbrowser/api/<host>/`, one file per method and path. When the editor holds unsaved changes, a
draft asks first: **Replace** drops your changes, **Keep mine** leaves the editor as it is, and
the network panel can open the request again.

The cookies, tokens and keys of a captured request - the `Cookie`, `Authorization`, API key and
token headers, secret query parameters and body fields - are variables named after the host,
`{{<host>-<name>}}`, in the editor and in the saved file. **Secrets of captured requests**
(`api-client.captureSecrets`, Settings › Network › API client) decides where their values go:

| Choice | What it does |
| --- | --- |
| **Into the private values** (the default) | The values the page sent go to the private values in `config.local.json`, which is not checked in; the request sends as the page did |
| **Leave the values out** | The variables stay without a value until you set them |

A value the capture held masked (`***`) is never known; the editor names each variable still
without a value. `Cookie` is often absent, since Chromium adds it below the point where the views
capture a request. A body that was too large, could not be checked for secrets or could not be
handed over by the view (another engine, a blob or a stream) is left out with a note saying which;
add it yourself. An address the capture held shortened or masked is marked: check the URL before
you send.

A captured request never sends more than the page did:

- A request that holds variable placeholders (`{{...}}`) the page wrote is not taken - it is
  skipped as `template`, so sending it can never fill in a secret.
- A body line that would send a project file (a `<` file include) is left out, with the note that
  the body was left out.
- Tokens in the path - reset and invite links, webhook and bot paths, long random segments -
  become variables, in the title and the file name too. `X-Session`, `X-Auth`, `X-Sid` and
  `X-Session-Id` count as secret headers; numbers and lists under a secret JSON key become
  variables.
- When a capture keeps a value in place of one the private values already held, the status line
  names the variable (*... got a new value in place of the one kept before*).

Each host gets a folder of its own: a host of only letters, digits and dots keeps its name
(`api.example.test/`); a host with `-` or `_` gets its name and a short tag
(`api-example-test-1a2b3c4d/`), so `api-example.test` and `api.example.test` never share one. An
untagged folder of such a host (`api-example-test/`) that holds only that host's requests is used
on while the tagged folder does not exist.

## Copy as code and export

**Copy as code** turns the open request into curl, HTTPie, `fetch` or a Playwright test; the
environment's plain values are filled in, each secret becomes an environment variable you set
first. The shell is chosen in **Shell for copied commands** (PowerShell, cmd or POSIX).
The **Export** tab - or **Export** in a collection's menu, with that collection chosen - writes a
folder or every request as a Postman v2.1 collection, a `.http` file or a curl
script to `.rbrowser/out/api-client/exports/`, keeping every `{{variable}}`.

## Checks, collection runs and benchmarks

A request can carry checks - status, a JSON value, a header, the response time - kept as
`# @rb-check` lines. **Run every saved request** (`⌘ K 1`) sends the collection, shows a report and
lists each failed check in the Findings panel. A saved request can be benchmarked a few times
(**Benchmark repeats**, 10 by default) in one or two environments to compare min, median, p95 and
max per phase - this is no load test; that is the [Load test](load-test) plugin.

## For AI agents

MCP `api_collections`, `api_run`, `api_history`, `api_run_collection`, `api_report`, `api_bench`
and `api_code` work on saved requests only: an agent cannot send a request of its own, allow a
host, import, export or read a secret. The network panel's `networkpanel_api_open` (a read
only) and `networkpanel_api_save` take captured requests in the same way and never keep a
secret's value.
