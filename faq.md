# FAQ and troubleshooting

## General

**Is rBrowser a replacement for my everyday browser?**
No. It is a development tool: it shows one site in many sizes and engines at once.

**Does it send anything anywhere?**
There is no telemetry: no usage data, logs or crash dumps leave your computer, and there is no
account. Logs stay in `%LOCALAPPDATA%\rBrowser\logs`; for a bug report you attach the
[diagnostics ZIP](#reporting-a-bug) yourself, with its secrets masked. rBrowser does make these
connections, each with a switch:

- the **update check** at every start, to GitHub - **Check for updates** (`updates.check`) or
  **Self-update** (`updates.enabled`) under **Settings › General › Updates**;
- the **plugin catalog's** index on GitHub, when the first-start wizard offers plugins or you
  install one - **Prefer the plugin catalog** (`plugins.catalog.preferRepository`);
- the **Chrome Web Store**, only when you install or check an extension - **Install from the
  Chrome Web Store** (`engines.chromium.extensions.allowWebStore`);
- downloads you start (WebKit, ffmpeg, adb, cloudflared), the portal in your network and a
  presentation through Cloudflare, all off until you ask.

Every endpoint, with what goes out, is in [Network connections](network-connections); what
rBrowser keeps on your computer is in [Data protection notes](data-protection).

**Is the WebKit view Safari?**
No. It is Playwright's WebKit build, close to Safari's engine but not Safari, and it is labelled
"WebKit (not Safari)".

**Which Firefox does it use?**
Your installed Firefox, with a profile of its own in `.rbrowser/out/ff-profile`. Your personal
profile is never touched.

**Linux or macOS?**
macOS 13 or later (Apple Silicon and Intel) is in every release; see
[Installation](installation#macos). Linux x64 comes as an archive and as deb and
rpm packages; see [Installation](installation#linux).

## Installation

**Windows says "Windows protected your PC".**
Builds are not code-signed yet. Choose **More info › Run anyway** for a package from rBrowser's
[releases](https://github.com/degoya/rBrowser/releases). See
[Installation](installation).

**Do I need Node.js?**
No; rBrowser ships its own and starts it only when WebKit, flows or Lighthouse need it. To use
your own, see [Engines](engines#the-node-sidecar).

**Which licences does rBrowser ship?**
GPL-3.0-or-later for rBrowser, MIT for the plugin SDK; every bundled component with its licence
is listed under **Settings › About › Licences** ([About and licences](about)).

## Projects

**rBrowser opened my project but flows, mocks or plugins do nothing.**
You have not trusted the project yet. The **Restricted** badge in the toolbar lists what is
blocked; choose **Trust this project**. When the protected files change, rBrowser asks again. See
[Workspace trust](workspace-trust).

**I set `ignoreCertificateErrors` in `config.json` and it is ignored.**
That key works only in `config.local.json`, so a shared config cannot switch off TLS checks for
everybody. Even there it applies only in a trusted project, like `network.proxy` and
`network.hostResolverRules`: a cloned repository could commit that file too. These switches take
effect at the next start after you trust the project; until then the log names each one that was
skipped. See [Workspace trust](workspace-trust) and [Configuration](configuration).

## Reporting a bug

1. Open **Settings › About** (`⌘ , A`) and choose **Copy version info**. Paste the block at the
   top of your report: it names the versions of rBrowser, its engines and APIs, and nothing of
   your folders. See [About and licences](about).
2. Click **Save diagnostics…** under **Settings › Advanced › Diagnostics** or on **Settings ›
   About**, or run the command **Create diagnostics ZIP** (`⌘ , D`). The Save dialog proposes
   `rbrowser-diagnostics-<date>-<time>.zip` on your Desktop; choose where it goes. The status bar
   names the path, and the settings show it with **Show in folder**. Cancelling writes nothing.
   From a terminal, `rbrowser diagnostics` writes the ZIP to `%LOCALAPPDATA%\rBrowser\diagnostics\`
   instead ([Command line](cli)).
3. Attach the ZIP to your report, with what you did, what you expected and what happened.

The ZIP holds the logs, the newest crash dumps, the versions of rBrowser, Chromium and the
other engines, the project config with secrets masked, and the list of plugins
([Command line](cli)). Nothing is uploaded, ever; you decide what to share. The logs
can name the pages you opened and the crash dumps are memory, so neither is free of page data: see
[Data protection notes](data-protection#the-diagnostics-zip).

**Where are the logs?** In `%LOCALAPPDATA%\rBrowser\logs`: `rbrowser.log` (rotated by size,
**Settings › Security & Privacy › Logs**) and Chromium's `cef.log`, which keeps to the same size
and number of files: when it grows past the size - checked at the start and once a minute - its
end moves to `cef.1.log` and it starts empty. Raise the detail under **Settings › Advanced › Log
level**: up to **info** Chromium writes only its errors to `cef.log`, from **debug** also its
warnings. rBrowser logs a warning when the grid is built again more than ten times a second. Tokens, cookies, `Authorization` headers and the values of
the config's `headers` are written as `***`.

**Many processes or much memory.** rBrowser logs its process count whenever it changes, with
the most frequent program names (`images=chrome.exe=12, …`), and the memory warning's log line
names them too. On Windows the Node sidecar runs in a job object, so the browsers it starts (for
Lighthouse, WebKit) end with it; a Lighthouse run leaves no browser or profile behind. If a
helper process could not be tied to rBrowser this way, the status bar says once that processes it
starts may keep running after it; the log names the cause.

**rBrowser says its Chromium is older than six weeks.** An old build may miss security fixes;
update rBrowser ([Updates](updates)). The hint shows only while updates are not checked at
the start, and can be switched off under **Settings › General › Updates**.

## Sync

**One view shows "desynced".**
The element you clicked does not exist or is hidden in that view — typical for a mobile menu
that replaces the desktop navigation. The other views carried out the click. Click the badge, or
press `⌘ S R`, and the view loads the active view's page again. For a burger menu that exists only
on mobile, `⌘ S N` before the click keeps that one click in the active view.

**Submitting a form only happened in one view.**
That is intended: forms are submitted once, in the view where you filled them, and the other
views follow to the result. Switch it off under **Settings › Sync › Leader submit**.

**Clicking in my page's canvas is not synced.**
Canvas content and closed shadow DOM cannot be addressed by selectors. Use the page message bus
`window.__rbrowser.bus` to sync such cases yourself ([Page API and message bus](page-api)).

## WSL

**rBrowser picks the wrong WSL networking mode.**
Set it by hand under **Settings › Automation › CDP proxy › WSL networking mode**
(`wsl.networkingModeOverride`). See [WSL setup](wsl-setup#find-your-networking-mode).

**Saving a file in WSL does not reload the views.**
rBrowser watches WSL projects through its helper `rbrowser-wsl`. Check **Settings › Reload &
Files**; if the helper cannot start, switch on the polling fallback. See
[WSL setup](wsl-setup).

**Playwright from WSL cannot connect.**
In NAT mode Windows' `127.0.0.1` is not reachable from WSL. Ask the MCP tool `cdp_endpoint` for
the address; it sets up a tunnel and includes the token. See [Playwright](playwright#playwright-from-wsl).

## Shortcuts

**A shortcut I want is refused.**
It belongs to the browser, DevTools, Windows, a page's `accesskey` or AltGr on some keyboard
layouts; the editor names which. Choose another key or reach the command through the leader
`Ctrl+Shift+Space`. See [Keyboard shortcuts](shortcuts) and the
[list of every command](keyboard-shortcuts).
