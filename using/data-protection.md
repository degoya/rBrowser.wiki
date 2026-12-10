# Data protection notes

rBrowser keeps what it collects **on your computer**. Nothing of it reaches the publisher: there is
no telemetry, no account and no upload of logs or crash dumps. The connections rBrowser makes are
listed with their switches in [Network connections](network-connections).

What you load into rBrowser is yours to look after. A page you test can show customer data, a
screenshot keeps it, a log names its address, and an AI agent you connect passes on what it reads.
**Work with test data and test accounts** wherever you can, and keep the files below out of
tickets, chat and version control unless you checked them.

On Windows the folders below are `%LOCALAPPDATA%\rBrowser` and `%APPDATA%\rBrowser`; on macOS
and Linux `~/.local/state/rBrowser` and `~/.config/rbrowser`; in the
[portable mode](installation#portable-mode) the `data\` folder beside
`rbrowser.exe`. `.rbrowser/out/` is the project's output folder, git-ignored by `rbrowser init`.

## What is kept where

| What | Where | What it can hold | How to delete it |
| --- | --- | --- | --- |
| **Browser profile** of the Chromium views, one per project | `%LOCALAPPDATA%\rBrowser\profiles\<project>-<hash>\`, named sessions in its `sessions\` folder | Cookies, cache, local storage and IndexedDB of every site you opened - logins included. Session cookies end when rBrowser closes unless **Keep session cookies** (`sessions.persistSessionCookies`, off) is on. On macOS the key that encrypts the cookies stays in the profile, not the Keychain: any program running as you can read them | **Clear a session's data…** (`⌘ E K`) for one session; the profile folder with rBrowser closed for all ([Sessions](sessions-and-environments#sessions)) |
| **Firefox profile** | `.rbrowser/out/ff-profile` | The same for the Firefox windows; your own Firefox profile is never touched | Delete the folder with rBrowser closed |
| **Login state** export | `.rbrowser/out/state/<session>.json` | The session cookies and `localStorage` of the project's sites (of every site with **Export every domain**, `sessions.stateExportAllDomains`, off) | Delete the file |
| **Screenshots**, bug reports, sitemap captures | `.rbrowser/out/screenshots/` (or **Screenshot folder**, `capture.dir`), `.rbrowser/out/reports/`, `.rbrowser/out/sitemap-capture/` | Whatever the pages showed. A bug report blacks out password fields; the [screenshot editor](screenshot-editor) redacts areas for real | Delete the files |
| **Visual regression baselines** | `.rbrowser/baselines/` - meant to be checked in | Whatever the pages showed when the baseline was taken | Take baselines of pages with test data only |
| **Videos** | `.rbrowser/out/video/<date-time>/` | Everything the views showed while recording | Delete in the Videos panel or the folder |
| **HAR exports** and network panel sessions | `.rbrowser/out/network-panel/` | See [below](#har-files) | Delete the files |
| **Logs** | `%LOCALAPPDATA%\rBrowser\logs` (`rbrowser.log`, `cef.log`) | Events, which can name the addresses of the sites and pages you opened; tokens, cookies, `Authorization` headers and the config's header values are written as `***` | They rotate by **Settings › Security & Privacy › Logs**; delete the folder with rBrowser closed |
| **Crash dumps** | `%LOCALAPPDATA%\rBrowser\User Data\Crashpad` | The memory of a crashed process, which can include page content; never uploaded | Delete the folder |
| **Diagnostics ZIP** | Where you save it; `%LOCALAPPDATA%\rBrowser\diagnostics\` from the command line | See [below](#the-diagnostics-zip) | Delete the file |
| **Basic auth credentials** | Windows Credential Manager, the macOS Keychain or the Secret Service, entries of `rbrowser/basic-auth` | User name and password per project and origin | **Remove** in the sign-in bar or the settings ([Basic auth](sessions-and-environments#basic-auth)), or in the system's store |
| **API client private values** | `api-client.secrets` in the project's `.rbrowser/config.local.json` | The values of `{{$secret …}}` | Remove the private rows in the [API client](api-client#variables) |
| **Settings and trust** | `%APPDATA%\rBrowser\settings.json`, `trust.json` | Your settings and the projects you trusted | Delete the files with rBrowser closed |
| **Instance files** | `%LOCALAPPDATA%\rBrowser\instances\` and `mcp\` | What tools on this computer need to reach the running rBrowser; the MCP token in them is new at every start, readable by you alone | The MCP file goes when the server stops; delete the folders with rBrowser closed |
| **Downloads** | `%LOCALAPPDATA%\rBrowser\extensions\`, `tools\`, `ms-playwright\` | Web Store extensions, ffmpeg, adb, cloudflared, WebKit | Their remove commands, or the folders |

**Everything at once**: close rBrowser, then delete `%LOCALAPPDATA%\rBrowser`, `%APPDATA%\rBrowser`
(or the portable `data\` folder, or the two folders on macOS and Linux), the projects'
`.rbrowser/out/` folders and the `rbrowser/basic-auth` entries of the system's credential store.

## HAR files

A HAR export (`⌘ P H`) holds the **full address of every request, query string included, as it
was sent**: a token, an e-mail address or a search term in a URL stays readable, unmasked. It
also holds the **response bodies** the views still have, up to 1 MiB each, which can be personal
data; it holds no request headers and no cookies. **Bodies in HAR exports**
(`network-panel.harBodies`, **Settings › Network › Mocks**) leaves the bodies out. A saved network
panel session masks the tokens in addresses and the cookie and authorization headers, but an
e-mail address or a search term stays. Read a HAR file before you share it. See
[Network panel](network-panel#har-export-and-import).

## The diagnostics ZIP

The ZIP for a bug report holds the logs, the versions, the project config,
the list of plugins and `processes.json` (rBrowser's processes by role, id and program, without
their command lines). Tokens, passwords, `Authorization` and `Cookie` lines, `Bearer`, `Basic`
and `Digest` values, the user and password in an address and the config's header values are
masked, and so are the values of the secret headers (`X-CSRF-Token` and the like) and of every
secret-named parameter of the one list the [bug report](screenshots) and the recorder use
(tokens and keys, `jwt`, session ids, signed-URL and SAML parameters; `code` stays readable,
since the log names its own error codes so). **Not masked**: the rest of a page's address in the logs.

**Crash dumps** go in only when you tick **Include crash dumps** beside **Save diagnostics**
(**Settings › Advanced › Diagnostics**) for that one ZIP, or pass `rbrowser diagnostics
--with-crash-dumps`; an MCP client's ZIP never holds one. A dump is memory and can hold passwords,
cookies and tokens. **Crash dumps in the diagnostics ZIP** (`logs.crashDumpsInBundle`, 3) caps how
many of the newest are taken. Nothing is uploaded; open the ZIP before you attach it.

## The portal: plain HTTP in your network

The [portal](portal) serves the page to your paired devices over **plain `http`** on one
address of your local network. Everything the page shows and every form input from a device
crosses the network unencrypted, readable by anyone who can listen on it. Use it in a network you
trust and with test data. The Portal panel lists each paired device with a name taken from its
browser's user agent and its IP address; the list lives only while the portal runs.

## The presentation over the internet

A [presentation](portal#present-over-the-internet) sends the page and every viewer's
requests through a Cloudflare Quick Tunnel. **Cloudflare, Inc. is a company in the USA**, so the
page and the viewers' IP addresses may be processed outside the EU, under Cloudflare's terms.
Present no real personal data. The presentation is off by default and needs your consent in the
Portal panel.

## AI agents over MCP

An AI agent connected to the [MCP server](mcp) can read what the views show - page
text and snapshots, console messages, network requests, errors, findings, screenshots and the
project config - and it sends what it reads to **its model provider**. rBrowser cannot see or
limit what happens there. Use test data, and keep the switches under **Settings › Security &
Privacy** as narrow as your task allows: **Allow evaluate** (`mcp.allowEvaluate`) and **Allow MCP
scripts** (`mcp.scripts.enabled`), both off. See
[What an agent sees](mcp#what-an-agent-sees).
