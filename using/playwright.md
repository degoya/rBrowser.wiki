# Playwright

Playwright (and any other CDP client) can drive the views of rBrowser's grid. It connects to
rBrowser's **CDP proxy** on `127.0.0.1` with `chromium.connectOverCDP`, and sees each Chromium
view as one page. rBrowser's own surface - the shell, the settings window, DevTools - is not
there.

For scripted runs over all views at once, [flows](playwright-flows) are the easier way;
this page is about connecting your own scripts.

## Switch the proxy on

The proxy is off by default. Only a person switches it on, never an MCP client:

| Setting | What it does |
| --- | --- |
| **Settings › Automation › CDP proxy › Enabled** (`cdp.enabled`) | The proxy runs on `127.0.0.1` |
| **Settings › Automation › CDP proxy › Port** (`cdp.port`) | A fixed port; empty takes a free port at every start |

Every start gets a new **token**. Without it the proxy answers nothing: no target list, no
socket.

Under the **CDP proxy** switch in **Settings › Automation** three icon buttons run the commands
below: show the endpoint, show the connect script, give the proxy a new token. Each tooltip names
the command's shortcut, the answer appears in the status bar, and while the proxy is off the
buttons are disabled and say to switch it on. The same commands are in the main menu
(≡ › App › CDP endpoint, ≡ › Flows).

## Get the endpoint and the token

- **MCP:** the tool `cdp_endpoint` answers with everything a script needs - only while a person
  has switched on **Allow evaluate** (`mcp.allowEvaluate`, Settings › Security & Privacy, off):
  the token is full control of the page, as `evaluate` is. Off, it answers `evaluate.disabled`
  and no token.

  | Field | What it is |
  | --- | --- |
  | `url` | `http://127.0.0.1:<port>`, for `connectOverCDP(url, { headers })` |
  | `headers` | `{ "Authorization": "Bearer <token>" }` |
  | `urlWithToken` | `http://127.0.0.1:<port>/t/<token>`, for clients that cannot send headers |
  | `webSocketDebuggerUrl` | The browser socket, `ws://127.0.0.1:<port>/devtools/browser/<id>` |
  | `snippet` | A ready `connectOverCDP` script with the header (also in `wsl` for WSL) |
  | `page` | With `target: <viewId>`: that view's `targetId` and its own page socket |
  | `wsl` | The URL from WSL (below) |

  It is only answered to authenticated MCP clients, since it carries the token. While the proxy
  is off, it names the setting to switch on.
- **By hand:** **Show the CDP endpoint for Playwright** (`⌘ , E`) shows the endpoint URL with its
  token in the shell; **Show the Playwright connect script** (`⌘ F C`) shows the same ready
  script as `snippet`.
- **New token:** **Give the CDP proxy a new token** (`⌘ , O`) replaces the token and ends every
  open connection. It has no MCP tool: rotating is a person's decision.

Keep the token out of your scripts: read it from the environment, as the example below does.

## Connect

Three forms, all with the same proof:

```ts
import { chromium } from 'playwright-core';

// 1. URL plus header - the recommended form.
const browser = await chromium.connectOverCDP(process.env.RBROWSER_CDP_URL!, {
  headers: { Authorization: `Bearer ${process.env.RBROWSER_CDP_TOKEN}` },
});

// 2. The token in the path, for clients without headers.
//    connectOverCDP('http://127.0.0.1:<port>/t/<token>')

// 3. The browser socket plus header.
//    connectOverCDP('ws://127.0.0.1:<port>/devtools/browser/<id>', { headers })
```

Prefer the header. A URL with the token in it ends up in error messages, Playwright's logs and
your shell history.

A request without the token, or with a wrong one, is refused with **HTTP 401**; Playwright's
`connectOverCDP` then fails. A request with a foreign `Origin` (a web page trying to reach the
proxy) or a `Host` other than the loopback (`127.0.0.1`, `localhost`, `[::1]`) gets **403**,
token or not.

`browser.close()` only disconnects: rBrowser and its views stay open.

## What a script sees

- **One context, one page per Chromium view**: `browser.contexts()[0].pages()`. Firefox and
  WebKit views are not CDP targets.
- **Not there**: the shell, the settings window, DevTools and the breakpoint analyser's page.
  They are missing from every list and cannot be attached by id.
- **No new pages or contexts**: `context.newPage()`, `browser.newContext()` and `page.close()` are
  refused - rBrowser makes and closes its views itself. Add a view in rBrowser instead.
- **No `context.newCDPSession(page)`**: Playwright opens a second browser session for it, which
  the proxy refuses. Connect a plain CDP client to the view's own page socket instead
  (`cdp_endpoint` with `target: <viewId>`, field `page.webSocketDebuggerUrl`).

### Which page is which view

Pages come in the browser's order, not the grid's. To find a view:

- **The page API** (`pageApi.enabled`, on by default) tells each page its view:

  ```ts
  const view = await page.evaluate(() => window.__rbrowser?.id);   // also label, width, index
  ```

- **The width:** each view is emulated at its breakpoint, so `window.innerWidth` is the
  breakpoint's width.
- **The target id:** `cdp_endpoint` with `target: <viewId>` names the view's `targetId`, the id
  `/json/list` (with the token) lists for each page.

## The views' size is rBrowser's

`page.setViewportSize()` has **no effect** in rBrowser. Each view's size is its breakpoint, scaled
to fit its cell, and every click and scroll is mapped through that scale. A client that changed it
would break the grid's layout and every input until the next resize. So the proxy answers the
size commands (`Emulation.setDeviceMetricsOverride` and its relatives, `Browser.setWindowBounds`)
without passing them on: your script goes on, the view keeps its size, and
`page.viewportSize()` reports a size the view does not have. Pick the view of the size you need.

The media features are rBrowser's as well. When it connects, Playwright sets them on every page
(`prefers-color-scheme: light`, `prefers-reduced-motion: no-preference`), which would turn a view
emulating dark mode light. The proxy answers `Emulation.setEmulatedMedia` the same way, so
`page.emulateMedia()` and the `colorScheme` or `reducedMotion` options have no effect either. Set
emulation in rBrowser ([Emulation and devices](emulation)) or with the MCP tool
`emulation_set`, not through Playwright. Any other emulation a script sets is undone when it
disconnects: rBrowser sets every view it touched back to its own emulation.

Clicks and other input from Playwright are in the page's CSS pixels; the proxy scales them to the
view, so `page.click()` hits its element in a scaled view too. Playwright's input and navigation
reach the view like your own, so the [sync](sync) settings apply to them.

## Playwright from WSL

Which way depends on WSL's networking mode ([WSL setup](wsl-setup)):

- **mirrored**: WSL shares Windows' `127.0.0.1`; the Windows URL works as it is.
- **NAT** (WSL's default): Windows' `127.0.0.1` is not reachable from WSL. rBrowser starts a
  tunnel, `rbrowser-wsl cdp-proxy`, that listens on `127.0.0.1` inside the distribution and
  carries each connection to the proxy. `cdp_endpoint` starts it the first time it is asked and
  answers the tunnel's URL in `wsl.url`. Without MCP, start it by hand from WSL:

  ```bash
  /mnt/c/Tools/rBrowser/rbrowser.exe cdp-tunnel --port <port>   # the proxy's Windows port
  ```

  It prints the port inside WSL and runs until you stop it. Without `--port` it takes
  `cdp.port`, so a fixed port in the settings saves looking it up.

The tunnel carries only bytes: the proxy still checks the token of every connection. For a client
that reads slowly or pauses it holds up to 32 MiB per connection (a large screenshot fits); a client
further behind is disconnected, and rBrowser's log says why. The tunnel needs the WSL helper
`rbrowser-wsl`, which ships in the Windows package.

## The example

The repository has a ready-to-run example in `examples/playwright/`: it connects and takes
one step per view (which view it is, and a screenshot at its breakpoint).

```bash
cd examples/playwright
npm install
RBROWSER_CDP_URL=http://127.0.0.1:<port> RBROWSER_CDP_TOKEN=<token> npm start
```

Or save the answer of `cdp_endpoint` to a file and name it: `RBROWSER_CDP_ENDPOINT=endpoint.json
npm start`. Inside WSL the example takes the answer's `wsl` route by itself. It needs Node
22.18 or newer (it runs TypeScript directly).

## Other CDP clients

Puppeteer and other CDP tools use the same endpoint and token
(`puppeteer.connect({ browserURL, headers })`). The same rules apply: no size changes, no new
targets, only the views.

## When it does not work

| Symptom | Cause |
| --- | --- |
| `connectOverCDP` fails with `401` | No token or an old one: every start and every rotation makes a new token. Ask `cdp_endpoint` again |
| `403` | A foreign `Origin` or `Host`: connect from a script on this machine, not from a web page |
| Nothing listens | The proxy is off (`cdp.enabled`), or the port changed (empty `cdp.port` takes a new one at every start) |
| From WSL nothing connects | NAT mode: use `wsl.url` of `cdp_endpoint`, or start `rbrowser.exe cdp-tunnel` |
| `rBrowser makes its views itself` | `newPage()` or `newContext()`: use the views that are there |
| The view does not change size or colour scheme | By design - see above; use rBrowser's emulation or `emulation_set` |
