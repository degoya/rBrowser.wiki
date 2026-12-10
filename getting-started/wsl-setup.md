# WSL setup

rBrowser is a Windows program. Your code, dev server and AI agent may live in WSL. Three things
connect the two: opening the project, reloading on save, and controlling rBrowser from WSL.

## Find your networking mode

WSL2 runs in one of two networking modes, and some steps differ:

```bash
wslinfo --networking-mode      # nat or mirrored
```

rBrowser detects the mode itself, per distribution: it asks `wslinfo --networking-mode` inside
the distribution, else reads `networkingMode` from your `%USERPROFILE%\.wslconfig`, else assumes
NAT (the WSL default). If it guesses wrong - an older WSL without `wslinfo`, a setting it cannot
read - set it by hand under **Settings › Automation › CDP proxy › WSL networking mode**
(`wsl.networkingModeOverride`: `auto`, `mirrored` or `nat`).

- **mirrored**: Windows and WSL share `127.0.0.1`, so tools in WSL reach rBrowser directly.
- **NAT**: WSL has an address of its own; rBrowser bridges the gap through its helper (below).

## Open a project inside WSL

Open the project through its Windows path:

```text
rbrowser.exe --project \\wsl.localhost\Ubuntu\home\me\my-site
```

The config in `.rbrowser/` is read directly. Flows in `.rbrowser/flows/` are loaded by the
Windows side as well.

## Your dev server

A dev server in WSL listening on `localhost:5173` is normally reachable from Windows as
`http://localhost:5173` (WSL's localhost forwarding). If it is not, add a host rule for the
project under **Settings › Network › Host resolver** (`network.hostResolverRules`, takes effect
only for trusted projects).

## Reload on save

File change events do not cross from WSL to Windows reliably. rBrowser therefore starts a small
Linux helper, `rbrowser-wsl watch`, inside your distribution. Saving a file
reloads every view within a second; a CSS change swaps the stylesheet without reloading the
page. If the helper cannot start, rBrowser falls back to polling. Details:
[Hot reload](hot-reload).

## The WSL helper

`rbrowser-wsl` is a small, statically linked Linux program that ships in the Windows package,
beside `rbrowser.exe`, so you install nothing inside WSL. rBrowser runs it with
`wsl.exe -d <distro> -e /mnt/c/.../rbrowser-wsl ...` straight from the Windows folder, so the
distribution needs its Windows drives mounted (the WSL default) and allowed to run programs from
them. The drives are found where the distribution mounts them: `/mnt` by default, or the
`[automount] root` its `/etc/wsl.conf` sets (`/` gives `/c/...`). rBrowser reads that once per
distribution and run, so after changing it restart rBrowser (and WSL, `wsl --shutdown`). A distribution that mounts them with `noexec`, or with an `fmask` that takes away the
execute bit, cannot run the packaged helper: copy `rbrowser-wsl` into the distribution and name
the copy in **Helper path** (`wsl.helperPath`). A stopped distribution is started. The helper watches files for reload on save and, in NAT mode, carries
the CDP tunnel for Playwright.

rBrowser checks the helper on every start (a protocol version and a one-time nonce), restarts it
after a crash with a growing delay and stops it when rBrowser quits. After five crashes within a
minute it gives up and polls instead; **Restart the WSL helper** (`⌘ R W`) tries again, also
after polling has taken over.

| Setting | What it does |
| --- | --- |
| **Settings › Reload & Files › WSL watcher › WSL distribution** (`wsl.distro`) | The distribution the helper runs in. Empty: the project's distribution, else your WSL default |
| **Settings › Reload & Files › WSL watcher › Helper path** (`wsl.helperPath`) | Another `rbrowser-wsl` than the packaged one, as a Linux or Windows path. Empty: the packaged one. MCP cannot change it |
| **Settings › Automation › CDP proxy › WSL networking mode** (`wsl.networkingModeOverride`) | `auto` (default), `mirrored` or `nat` |

When something is wrong, rBrowser says what: WSL is not installed or has no distribution
(`wsl --install`), the distribution named in the settings does not exist, the helper could not
start (check that Windows drives are mounted in the distribution, or set **Helper path**), or the
helper comes from another rBrowser version (install the package again, so both match).

## Claude Code and other MCP clients in WSL

*(built, not yet accepted on Windows; step by step in [Set up MCP](mcp-setup))*

Use stdio and point the client at rBrowser's MCP bridge on Windows, the copy rBrowser keeps in
`%LOCALAPPDATA%\rBrowser\mcp-bridge\`; this works over WSL interop in both networking modes:

```bash
claude mcp add rbrowser -- /mnt/c/Users/<you>/AppData/Local/rBrowser/mcp-bridge/rbrowser-mcp.exe mcp
```

When the distribution mounts the Windows drives elsewhere (`[automount] root` in
`/etc/wsl.conf`), the line rBrowser shows and copies for it follows that root - with
`root = /win/` it starts `/win/c/Users/...` - and the bridge reads a drive path under the same root.

The bridge forwards to the running rBrowser of the project, so the agent drives the views you
see, and never holds the program folder. Without a running instance it says so. See [MCP server](mcp).

## Playwright in WSL

*(built, not yet tried on Windows; NAT mode needs the WSL helper, which the package carries from
0.8 on)*

Switch on the CDP proxy first (**Settings › Automation › CDP proxy**, `cdp.enabled`). Then ask
rBrowser for the address with the MCP tool `cdp_endpoint`; its `wsl` field is the route from
your distribution, with the access token in `headers`:

- **mirrored** mode: `127.0.0.1:<port>` works directly - `wsl.url` is the Windows URL.
- **NAT** mode: `cdp_endpoint` starts a tunnel (`rbrowser-wsl cdp-proxy`, listening on
  `127.0.0.1` inside the distribution) and answers its URL in `wsl.url`. Without MCP, start it
  by hand: `/mnt/c/Tools/rBrowser/rbrowser.exe cdp-tunnel --port <port>` prints the port inside
  WSL and runs until you stop it. The proxy checks the token for tunnelled connections too.

```ts
const browser = await chromium.connectOverCDP(url, { headers: { Authorization: `Bearer ${token}` } });
```

Do not rely on `page.setViewportSize()`: rBrowser owns each view's size, and the call has no
effect. The details, the token forms and an example are on [Playwright](playwright).
