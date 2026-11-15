# Network panel, mocks and HAR

DevTools show the requests of one view. A responsive page loads different images (`srcset`),
scripts or API answers per breakpoint; the network panel puts the requests of **every view in one
list** and marks where they differ. It also mocks, blocks and rewrites requests for the whole
grid, maps them to local files or another server, holds them at breakpoints, composes and
repeats them, saves sessions, exports and imports HAR files, and switches the cache off.

## Keys

| Keys | Command | What it does |
| --- | --- | --- |
| `⌘ P N` | Show the network panel | Opens the panel in the plugin panels window |
| `⌘ P M` | Switch the mocks on or off | For this session |
| `⌘ P H` | Export the requests as HAR | Writes `.rbrowser/out/network-panel/<date>.har` |
| `⌘ P R` | Switch the request breakpoints on or off | For this session ([below](#the-http-debugger)) |
| `⌘ R N` | Switch the cache off or on | In every Chromium view, for this session |
| `⌘ R D` | Clear the site data of every view | Cookies, storage and caches of each view's site; the panel asks first |

`⌘` is the leader `Ctrl+Shift+Space`.

## The request list

The panel's parts are tabs: **Requests**, **Mocks**, **Breakpoints**, **Compose** and **Sessions**.
In **Requests**, one row per method and URL, with a dot per view and what each view saw (status,
size, time). The list stays fast with thousands of requests, since only the rows on screen are
drawn; it takes one Tab stop, then the arrow keys, Home and End walk it and Enter opens a request.

- **only some views** - some views did not load it (a `srcset` picked another image);
- **differs** - the views got different status or size;
- **failed**, **blocked** - no answer, or blocked by a rule.

Filter by type, status (ok, error, failed), URL text, or **Differences only**. The detail shows
each view's status, size, time, MIME type, whether it came from the cache, and the response body
while the view still holds it. **Mock this request** switches to the Mocks tab with the rule editor and the
request filled in; **Close the request** closes the detail. A note about the list stands once
above it, not in every row. **Clear site data** asks first, in the panel
itself. Bodies (by MIME type), headers and the editable fields of held and composed requests
show in [syntax colours](devtools-panels#syntax-colours) (`ui.syntaxHighlight`).

## Mocks, blocking and rewrites

Rules come from two places:

- **The project's mock files** `.rbrowser/mocks/*.json`, checked in for the team. They are
  project content, so they apply **only in a [trusted workspace](workspace-trust)**; in an
  untrusted one the panel lists them as blocked. Withdrawn trust stops them at once.
- **Your block list**, **Settings › Network › Blocking** (`network-panel.block`): URL patterns
  blocked in every view, trusted workspace or not.

Rules you add in the panel or over MCP, and HAR imports, go to the plugin's own files in
`.rbrowser/out/network-panel/mocks/` (also only applied under trust). The file format is on
[Mock files](mocks).

A rule matches a URL pattern (a glob with `*` and `?`, or a regular expression), optionally a
method and a resource type; the first matching rule wins. It then

- **mocks** the response: status, headers, a body (text, JSON, base64 or a file below the mocks
  folder) and a delay;
- **blocks** the request;
- **rewrites** it: another URL, request and response headers set, added or removed, query
  parameters set or removed, and a text in the response body replaced by a regular expression
  (bodies up to **Largest rewritten body**, `network-panel.rewrite.maxBodyBytes`, 4 MiB; a larger
  one is left as it is and counted as skipped);
- **maps it to a local file** (`mapLocal`): a folder the URL's path is taken below, or one file -
  only below the project or a folder of **Map local folders** (`network-panel.mapLocalRoots`); or
- **maps it to another server** (`mapRemote`): host, port and path prefix swapped, `Host` and
  `Origin` following - the live API to `localhost:3001`.

The panel's rule editor writes mocks, blocks and URL or header rewrites; the local and remote
maps and the header, query and body operations are written in the mock files
([Mock files](mocks)).

The panel's **Mocks and blocking** part lists every file and rule with its hits, switches single
rules on or off, and shows a rule the app rejected with the reason. `⌘ P M` switches all mocks for
the session; **Mocks on at start** (`network-panel.mocksEnabled`) decides the start.

## HAR export and import

**Export HAR** (`⌘ P H`) writes HAR 1.2 to `.rbrowser/out/network-panel/`: one merged file, or
one file per view, with the response bodies the views still hold (at most 1 MiB each;
**Bodies in HAR exports**, `network-panel.harBodies`).

**Import HAR** takes a `.har` file below `.rbrowser/` and turns it into replay mocks, one rule per
method and URL. It needs a trusted workspace.

## The HTTP debugger

> **Built for 0.8, not accepted on Windows yet.** Chromium views only: Firefox and WebKit
> requests are not held, composed or mapped.

Three tabs beside **Requests** and **Mocks**: **Breakpoints**, **Compose** and **Sessions**.

### Breakpoints

A breakpoint holds a request before it leaves (stage **Request**) or its response before the
page gets it (stage **Response**): a URL pattern (glob or regular expression), optionally a
method and a resource type, for every view or the views you pick. **Add breakpoint** makes one;
`⌘ P R` switches them all on or off for the session.

Held requests appear at the top of the tab, one per view: method, URL, headers and body of a
request, status, headers and body of a response - all **editable**. **Continue** sends it on
with your changes and **Abort** fails it; **Continue for all views** and **Abort for all views**
do the same for the request every other view holds. A forgotten pause never hangs the grid: after
**Breakpoint timeout** (`network-panel.breakpoints.timeoutMs`, 30 s; 0 waits for you) a held
request goes on unchanged. Cookies and tokens show as `***`; sent back as they are, they stay
unchanged. A body cut to the limit replaces the original when you send it back.

### Compose and repeat

**Compose** sends a request of your own - method, URL, headers, body - from rBrowser's core, not
from the page, in the **context of a view**: its cookies, user agent and extra headers (or no
view: no cookies). **Repeat** sends a captured request again the same way, with edits; **Repeat
10x** sends it ten times in a row, one after another, with the times - no load test. The results
list status, headers, body and time, cookies and tokens masked. Neither follows a redirect: a 3xx
comes back with its `location`, so your view's cookies never travel to another host. A repeat
edited to another origin leaves the captured cookies and tokens behind.

### Sessions

**Save session** writes the requests of every view as HAR into
`.rbrowser/out/network-panel/sessions/<name or time>.har`, with rBrowser's marks per entry
(`_view`, `_breakpoint`, `_partial`, `_differs`) and the secrets masked. **Open** shows a saved
session in the list for display only - nothing of it is applied - and **Back to live requests**
returns.

## Settings

**Settings › Network** ([reference](settings#mocks)): **Mocks** (mocks on at start, the
mocks folder, bodies in HAR exports, and the HTTP debugger's **Breakpoint timeout**
`network-panel.breakpoints.timeoutMs`, **Compose and repeat over MCP**
`network-panel.allowComposeFromMcp`, **Map local folders** `network-panel.mapLocalRoots` and
**Largest rewritten body** `network-panel.rewrite.maxBodyBytes`), **Blocking** (the block list)
and **Cache** (cache off at start, `network-panel.cacheDisabled`).

## MCP

| Tool | What it does |
| --- | --- |
| `networkpanel_list` | The requests of every view, grouped, with filters (`search`, `types`, `status`, `differences`) |
| `networkpanel_body` | One response body (cut to 32 KiB) while the view holds it |
| `networkpanel_mocks` | The mock files and rules with hits and rejections, and the block list |
| `networkpanel_mock_add` | Adds a mock, block or rewrite rule |
| `networkpanel_mock_remove`, `networkpanel_mock_enable` | Removes a rule (a project file's rule is switched off instead) or switches one on or off |
| `networkpanel_mocks_toggle`, `networkpanel_cache_toggle` | All mocks, or the cache, on or off for the session |
| `networkpanel_har_export`, `networkpanel_har_import` | HAR export; HAR import as replay mocks |
| `networkpanel_breakpoint_add`, `networkpanel_breakpoint_remove`, `networkpanel_breakpoint_enable`, `networkpanel_breakpoints_toggle` | The HTTP debugger's breakpoints: add one (pattern, method, resource type, stage, views), remove or switch one, or all of them for the session |
| `networkpanel_debug` | The held requests (masked), the breakpoints, the composed results and the limits in force |
| `networkpanel_continue`, `networkpanel_abort` | Let a held request go on, with edits, or fail it; `allViews` for the same request in every view |
| `networkpanel_compose`, `networkpanel_repeat` | Send a request of your own, or a captured one again, from a view's context |
| `networkpanel_session_save`, `networkpanel_session_open`, `networkpanel_sessions_list` | Save the capture as a HAR session, open one for display, list them |

`networkpanel_mock_add` and `networkpanel_har_import` need a trusted workspace and, over MCP,
**Settings › Security & Privacy › Allow evaluate** (`mcp.allowEvaluate`): a mocked response is
content the page runs. Clearing site data is a person's decision only and has no MCP tool. The
core's `network_requests` stays available ([MCP tools](mcp-tools)).

The core offers the HTTP debugger without the prefix too: `network_breakpoints` (`action`
`list`, `add`, `remove`, `enable`), `network_continue`, `network_abort`, `network_compose` and
`network_repeat`. A continue **with edits** - and the plugin's `networkpanel_continue`,
`networkpanel_compose` and `networkpanel_repeat` - needs **Allow evaluate**: an edited request
or response is content the page gets. `network_compose` and `network_repeat` - and the plugin's `networkpanel_compose` and
`networkpanel_repeat` - answer only while
**Compose and repeat over MCP** (`network-panel.allowComposeFromMcp`, off) is on - a protected
setting only a person switches, because they send with the cookies of your views. **Map local
folders** (`network-panel.mapLocalRoots`) is protected the same way: an agent cannot widen what
map local may read. Every answer is masked, and the body of a held request leaves over MCP only
with **Allow evaluate** on (`bodyWithheld: true` otherwise).

## Limits today

- Firefox and WebKit views are neither listed nor intercepted - not held, composed or mapped
  either; the panel names them.
- The panel has no editor for `mapLocal`, `mapRemote` and the header, query and body operations
  of a rewrite yet; write them in the mock files.
- A HAR export has no request headers and no timing phases yet.
- At most 256 rules apply at once; a mock body is at most 4 MiB from a file.
