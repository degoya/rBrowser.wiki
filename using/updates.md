# Updates

rBrowser keeps itself up to date from its signed
[releases](https://github.com/degoya/rBrowser/releases).

## How it works

- At every start rBrowser looks for a newer version. A newer version appears in the status bar
  with its version, its download size and the start of its release notes.
- **Install and restart** - the button in the status bar, under the **Self-update** switch in
  **Settings › General › Updates**, or `⌘ , I` (`update.install`) - downloads the release, checks
  that it is signed by rBrowser's release key and that its SHA-256 matches, replaces the program
  folder and starts the new version. **Check for rBrowser updates** (`⌘ , U`, `update.check`,
  also under the switch) looks right away.
- If the new version does not start properly, the previous version comes back by itself at the
  next start. Your own files in the program folder, the `portable` marker and the `data` folder
  are never touched.
- `rbrowser-updater.exe` beside `rbrowser.exe` does the switch; keep it in the folder.
- An MCP client connected through the bridge `rbrowser-mcp` may stay connected: on Windows it
  runs rBrowser's copy outside the program folder, which the new version brings up to date at its
  start ([Set up MCP](mcp-setup#while-a-client-is-connected)).
- With other rBrowser windows open (other projects), Install and restart waits: the status bar
  says to close them, and its **Install and restart** button tries again. With **Install updates
  automatically** at *When rBrowser closes*, the last window to close installs the update.
- When the published update information has expired, rBrowser reports itself up to date. A
  download that a newer version replaced is removed.

**Settings › About** (`⌘ , A`) shows the version you run.

## Settings

Under **Settings › General › Updates**:

| Setting | Default | What it does |
| --- | --- | --- |
| **Self-update** (`updates.enabled`) | on | Let rBrowser update itself from signed releases. Off: nothing is fetched and nothing installed; update by unpacking the new ZIP |
| **Update channel** (`updates.channel`) | Automatic | Which releases are offered (below) |
| **Check for updates** (`updates.check`) | At every start | Off checks only when you ask (`⌘ , U`) |
| **Install updates automatically** (`updates.autoInstall`) | Off | *When rBrowser closes*: an offered update is downloaded in the background and installed when you quit; the next start is the new version. Quitting never waits for a download that has not finished |

None of these settings can be changed by an AI agent over MCP.

### Channels

- **Stable**: releases only (`0.9.0`, `1.0.0`).
- **Beta (pre-releases)**: pre-releases (`0.9.0-beta.3`) and releases.
- **Automatic** (the default): beta for a pre-release build, so a beta is offered the next beta
  and the release; stable for a release build. Stable or Beta, once chosen, applies whatever the
  build.

## Package managers and other installations

| Installed with | What rBrowser shows |
| --- | --- |
| The ZIP (a folder) | Install and restart |
| The Windows MSI | The release page, to download and run the new MSI, which replaces the old version; rBrowser never installs over the MSI's files itself |
| Scoop | `scoop update rbrowser` |
| winget | `winget upgrade degoya.rBrowser` |
| Homebrew (the cask, running from Homebrew's own folder) | `brew upgrade rbrowser` |
| The Linux deb package | `sudo apt update && sudo apt install --only-upgrade rbrowser` |
| The Linux rpm package | `sudo dnf upgrade rbrowser` |
| The macOS app (DMG or ZIP) | **Open the download page**: the release page, to install the new DMG or ZIP over the app; it never installs and restarts by itself |
| Anything else (the Linux archive, a build from source, a folder rBrowser may not write) | The release page, to download by hand |

## The old-engine notice

While updates are not checked at the start, rBrowser shows a notice when its built-in Chromium
is **older than six weeks**, so you know to get a newer version; **Warn about an old browser
engine** (`updates.cefAgeWarning`, on) switches the notice off.

## For AI clients (MCP)

- `update_status`: channel, installed and offered version, size, notes, how this installation
  updates, the state and the last problem.
- `update_check`: checks now and answers the status.
- `update_install`: asks you - rBrowser shows the offer with its button; nothing installs without
  your click.

## When an update fails

The status bar names the reason (no connection, a refused release, a failed download, no space,
a folder that cannot be written). A refused release is never installed. When the old version
does not end or the folder cannot be switched because something still runs from it, the reason
names what, by role and program - most often an MCP client registered with `rbrowser.exe mcp`,
which runs from the program folder for its session
([Set up MCP](mcp-setup#while-a-client-is-connected)). End that client session,
or register the bridge `rbrowser-mcp` instead, and choose **Install and restart** again. If a
switch could not be taken back, recover by hand: close rBrowser, move each entry of `.failed-<version>` aside and each
entry of `.previous` back into the program folder (or unpack the previous ZIP over it), then
delete `%LOCALAPPDATA%\rBrowser\update\journal.json` (`data\local\update\journal.json` in
[portable mode](installation#portable-mode)).

0.9.0-beta.1 does not update itself; update it once by unpacking the 0.9.0-beta.2 ZIP.

## Code signing (prepared)

The builds are unsigned, so Windows SmartScreen asks once per file
([Installation › Windows SmartScreen](installation#windows-smartscreen)). The
packaging can already sign `rbrowser.exe`, `rbrowser.dll` and the CEF libraries with an
Authenticode certificate, SHA-256 with a timestamp; it is switched on together with the public
release.
