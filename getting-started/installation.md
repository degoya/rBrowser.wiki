# Installation

## Requirements

- **Windows 10 or 11, x64**, **macOS 13 or later** (Apple Silicon or Intel, see
  [macOS](#macos)) or **Linux x64** (see [Linux](#linux)).
- **Firefox** (optional, version 140 or newer): installed the usual way, if you want Firefox
  views. rBrowser drives your installed Firefox with a profile of its own; it never touches your
  personal profile. See [Engines](engines#firefox).
- **Node.js is not needed.** The package carries its own pinned Node runtime for WebKit, flows and
  Lighthouse. You can point rBrowser at another one under **Settings › Engines › Node runtime**
  (`engines.nodePath`); it must have the same major version, see [Engines](engines).
- **WSL** (optional): only if your projects live inside a WSL distribution; see
  [WSL setup](wsl-setup).

## Install

Each release has two Windows downloads on rBrowser's
[releases](https://github.com/degoya/rBrowser/releases) page, both listed in its `SHA256SUMS`:
the portable ZIP below, and the [installer](#the-msi-installer)
`rbrowser-<version>-windows-x64.msi`. Neither needs administrator rights.

The ZIP is portable: no installer.

1. Unpack the whole `rbrowser-<version>-windows-x64.zip` into a folder of your own, e.g.
   `C:\Tools\rbrowser-<version>-windows-x64`. Do not start `rbrowser.exe` from inside the ZIP,
   and do not put it on a WSL share (`\\wsl.localhost\...`): the browser sandbox refuses both.
2. Start `rbrowser.exe`. At the first start the [setup wizard](first-start)
   opens.

**Replacing the folder by hand.** Close every rBrowser window first. On Windows, rBrowser's
Chromium child processes still running a few seconds after it ends are ended with it, so nothing
of rBrowser itself keeps the folder in use. An MCP client set up with the bridge `rbrowser-mcp`
([Set up MCP](mcp-setup)) runs rBrowser's copy of it in
`%LOCALAPPDATA%\rBrowser\mcp-bridge\`, so it may stay connected while you replace the folder; keep
`rbrowser-mcp.exe` in the new folder, because rBrowser brings its copy up to date from there at
every start. In [portable mode](#portable-mode) the copy lies in `data\local\mcp-bridge\` inside
the folder: keep `data\` and replace the rest. A client registered with `rbrowser.exe mcp` or
`rbrowser.com mcp` runs from the program folder and holds it for the whole of its session: end
those client sessions before you delete or overwrite the folder. The
[self-update](updates) names what still holds the folder.

To check the download, keep `SHA256SUMS` from the same release beside the ZIP and run
`sha256sum -c --ignore-missing SHA256SUMS` (Git Bash or WSL). Two builds of one commit give the
same ZIP, byte for byte.

### The MSI installer

`rbrowser-<version>-windows-x64.msi` installs the same files as the ZIP **for your user only**,
without administrator rights: the program goes to `%LOCALAPPDATA%\Programs\rBrowser`, with an
**rBrowser** entry in your Start menu. Double-click it, or from a terminal:

```powershell
msiexec /i rbrowser-<version>-windows-x64.msi        # add /qn for a silent install
msiexec /x rbrowser-<version>-windows-x64.msi        # uninstall
```

- **Updates.** An installed rBrowser offers a new version as a download and never replaces the
  installer's files itself; install the new MSI and it replaces the old version (see
  [Updates](updates)). A newer version already installed refuses an older MSI.
- **Uninstalling** (Windows **Settings › Apps**, or `msiexec /x`) removes only what the MSI
  installed. Your settings (`%APPDATA%\rBrowser`), logs, browser profiles and downloaded tools
  (`%LOCALAPPDATA%\rBrowser`) stay; delete those folders yourself to remove them too.
- **Unsigned**, like the ZIP: Windows SmartScreen may warn before it starts, see
  [Windows SmartScreen](#windows-smartscreen).

### From a terminal

In PowerShell or cmd, type `rbrowser`, not `rbrowser.exe`: that runs `rbrowser.com`, the console
twin, which waits for a command and shows its output (`rbrowser.exe` is a window program; a shell
neither waits for it nor shows what it prints). In the app folder PowerShell needs `.\`:

```powershell
cd C:\Tools\rbrowser-<version>-windows-x64
.\rbrowser init --url https://example.com
```

To type `rbrowser ...` in any folder, put the app folder on your `PATH`: **Settings › System ›
About › Advanced system settings › Environment Variables**, select `Path` under your user
variables, **Edit › New**, paste the folder, and open a new terminal. See
[Command line](cli).

### What is in the ZIP

| In the folder | What it is |
| --- | --- |
| `rbrowser.exe`, `rbrowser.dll` | rBrowser: Chromium's sandboxed start-up program with rBrowser's icon and version, and the app itself |
| `rbrowser-updater.exe` | Installs an update and starts the new version ([Updates](updates)) |
| `rbrowser.com` | The console twin for PowerShell and cmd: `rbrowser ...` in a terminal waits for a command and shows its output |
| `libcef.dll`, `*.pak`, `*.dat`, `*.bin`, `locales\` | The Chromium runtime (CEF), with its English, German, Spanish and French language files |
| `ui\` | The shell UI: toolbar, settings, dialogs |
| `node\node.exe` | The pinned Node runtime, with its `LICENSE` |
| `sidecar\` | The Node sidecar (`dist\main.js` and Playwright's `playwright-core`), which runs WebKit, flows and Lighthouse; started only when one of them is needed |
| `plugins\` | Every first-party plugin, signed; only the ones you choose are installed ([Plugins](plugins#which-plugins-are-installed)) |
| `crash_reporter.cfg` | Keeps crash dumps on this machine; nothing is uploaded |
| `README.txt` | Start, SmartScreen, portable mode, diagnostics |
| `VERSION.txt` | The version, the commit and the bundled CEF and Node versions |
| `LICENSE`, `NOTICE`, `THIRD-PARTY-LICENSES.txt`, `licenses\chromium-credits.html` | rBrowser's licence (GPL-3.0-or-later), the bundled third-party software, the full licence texts of every shipped component, Chromium's credits |
| `CHANGELOG.md` | What changed |

The `rbrowser-wsl` helper is not in the package yet. WebKit is not in it either: you
download it once, see below.

### Windows SmartScreen

The builds are **unsigned**. On first start Windows Defender SmartScreen may say *"Windows
protected your PC"*. Choose **More info › Run anyway** — only for a ZIP or MSI you downloaded
from rBrowser's [releases](https://github.com/degoya/rBrowser/releases). Windows remembers the
decision for this file.

Code signing is **prepared but switched off**: the packaging can sign `rbrowser.exe`,
`rbrowser.dll` and the CEF libraries with an Authenticode certificate (SHA-256, with a timestamp),
and the release workflow is ready for it. It is switched on with the public release
*(planned, 1.1)*; until then no signature is checked or shown. See [Updates](updates).

### Portable mode

Create an empty file named `portable` (no extension) beside `rbrowser.exe`. Settings, logs and
browser profiles then live in a `data\` folder beside `rbrowser.exe` instead of your user
profile. Delete the file to switch back; the `data\` folder stays until you delete it. The ZIP
never carries `portable` or `data\` itself.

### Downloaded on demand

- **ffmpeg** (LGPL build) is downloaded only when you ask for it - **Video: download ffmpeg**
  (`⌘ X F`) after the first recording told you what it needs - checked against its SHA-256 and
  stored in `%LOCALAPPDATA%\rBrowser\tools\ffmpeg\<version>\`. See
  [Video recording](video). *(built, 0.8; the download mirror is not online yet)*
- **WebKit** is Playwright's build of the version the bundled `playwright-core` names. **Update
  engines (download WebKit)** (`⌘ V U`, or the command palette) downloads it into
  `%LOCALAPPDATA%\rBrowser\ms-playwright` (**Settings › Engines › WebKit/Playwright ›
  Playwright browsers folder** chooses another folder); the status line shows the progress, and
  a second run says it is installed already. The archive is checked against a SHA-256 pin. See
  [Engines](engines).

## macOS

> Built and published with every release; not yet tried on a Mac by the team. Code signing by a
> registered developer and notarisation come later *(1.1)*.

**Requirements:** macOS 13 or later. There is one build per processor - pick the one for your Mac
(Apple menu › **About This Mac**, *Chip*), from rBrowser's
[releases](https://github.com/degoya/rBrowser/releases):

| Your Mac | File |
| --- | --- |
| Apple Silicon (M1 and later) | `rbrowser-<version>-macos-aarch64.dmg` or `.zip` |
| Intel | `rbrowser-<version>-macos-x86_64.dmg` or `.zip` |

**Install.** Open the DMG and drag **rBrowser** into **Applications**, or double-click the ZIP and
move `rBrowser.app` into **Applications**. With Homebrew instead:

```bash
brew install --cask degoya/rbrowser/rbrowser
```

**First start - Gatekeeper.** The app is signed ad hoc, not notarised, so macOS refuses it at the
first start. Either:

- open **System Settings › Privacy & Security**, scroll to the message about rBrowser, click
  **Open Anyway**, start rBrowser again and confirm (on macOS 14 and earlier, a right-click on
  rBrowser and **Open** does the same); or
- remove the quarantine flag once in Terminal:

  ```bash
  xattr -dr com.apple.quarantine /Applications/rBrowser.app
  ```

macOS remembers the decision. Only do this for a build from rBrowser's releases; `SHA256SUMS` in
the release lists the checksum of every file (`shasum -a 256 -c SHA256SUMS` on a Mac).

**No keychain prompt.** rBrowser keeps the key that encrypts its browser profile's cookies in the
profile, not in the login keychain, so macOS asks for no keychain password at the start or after
an update. Only [Basic auth](sessions-and-environments#basic-auth) credentials go to the
Keychain, when you save one.

**Updates.** rBrowser does not replace itself on macOS: when a new version is out it says so and
**Open the download page** opens its release page; install the new DMG or ZIP over the old app.
Installed with Homebrew: `brew upgrade rbrowser`. See [Updates](updates).

**Command line.** The executable inside the bundle takes the same commands as on Windows:

```bash
/Applications/rBrowser.app/Contents/MacOS/rbrowser --help
/Applications/rBrowser.app/Contents/MacOS/rbrowser open ~/work/my-site
```

The Homebrew cask also puts `rbrowser` on your `PATH`.

**Window buttons and the Window menu.** Every window of rBrowser - the main window, Settings,
reports, the sitemap gallery, page windows and views popped out - has the close, minimise and
zoom buttons in its title bar. The menu bar has a **Window** menu with **Minimize** (`Cmd+M`)
and **Close Window** (`Cmd+W`), which act on the window in front.

**Not on macOS yet:**

- Firefox and WebKit inside the grid cells: they open as windows of their own.
- The right mouse button on a label strip, the middle-button pan of the canvas, the title bar in
  rBrowser's dark theme, a dialog for an error before the window opens (it goes to the terminal).
- Shortcuts are shown with `Ctrl`, not the macOS symbols; the bindings are the Windows ones.
- The Chromium sandbox of the helper processes.
- Folders after the Linux pattern, not `~/Library`: settings in `~/.config/rbrowser/`, logs,
  profiles and instance files in `~/.local/state/rBrowser/` (logs in `logs/`).
  `brew uninstall --zap --cask rbrowser` removes both.

`rbrowser diagnostics --out <folder>` packs the logs and the settings (secrets masked) into a ZIP
for a bug report, as on Windows.

The app bundle carries its own pinned Node runtime and the sidecar (`rBrowser.app/Contents/Resources`),
so WebKit views, flows and Lighthouse run as on Windows; Node.js need not be installed. WebKit,
Playwright's build, is downloaded once with **Update engines** into
`$XDG_STATE_HOME/rBrowser/ms-playwright` (else `~/.local/state/rBrowser/ms-playwright`); each
WebKit view opens as a window of its own (see [Engines](engines#webkit)).

## Linux

rBrowser for Linux x64 comes as an archive, `rbrowser-<version>-linux-x64.tar.gz`, and as deb and
rpm packages (`rbrowser-<version>-linux-x64.deb`, `.rpm`). The packages install into
`/usr/lib/rbrowser`, link `rbrowser` into `/usr/bin` and add a menu entry, with the Chromium
sandbox set up:

```bash
sudo apt install ./rbrowser-<version>-linux-x64.deb   # Ubuntu, Debian
sudo dnf install ./rbrowser-<version>-linux-x64.rpm   # Fedora
```

From the archive, unpack it anywhere and start `./rbrowser` (or `./rbrowser open <project>`) in a
graphical session (X11, or Wayland through XWayland).

**The Chromium sandbox.** Chromium runs pages in a sandbox: the kernel's unprivileged user
namespaces or the setuid helper `chrome-sandbox` beside the program. rBrowser checks before
Chromium starts:

- **No user namespaces at all** and no setuid helper: rBrowser stops with a message (in a dialog
  when started from the desktop) that names the commands below.
- **Ubuntu 23.10 and later, Ubuntu 24.04 included**, restrict the namespaces with AppArmor. With
  no setuid helper rBrowser starts anyway and notes it in its log; Chromium then starts only if an
  AppArmor profile allows `rbrowser`.

The deb and rpm install the helper root's and setuid, so both cases are covered. For the archive,
once, in its folder: `sudo chown root:root chrome-sandbox && sudo chmod 4755 chrome-sandbox`.
`--no-sandbox` (or **Settings › Engines › Chromium/CEF › Chromium sandbox** off,
`engines.chromium.sandbox`) starts without the sandbox, at your own risk.

**What the system needs:** Chromium's libraries - on Ubuntu and Debian `libnss3 libgbm1
libxkbcommon0 libasound2t64 libatk-bridge2.0-0t64 libcups2t64 libxcomposite1 libxdamage1
libxrandr2 libpango-1.0-0 libcairo2`, on Fedora `nss mesa-libgbm libxkbcommon alsa-lib
at-spi2-atk cups-libs libXcomposite libXdamage libXrandr pango cairo`. Firefox views use the
installed Firefox; the Snap edition may not reach rBrowser's profile folder, the Flatpak edition
is not supported. WebKit views: **Update engines** downloads the WebKit build Playwright makes for
the distribution - Ubuntu 22.04, 24.04 or 26.04 (and their derivatives), Debian 12 or 13; any other
distribution takes the Ubuntu 24.04 build - into `$XDG_STATE_HOME/rBrowser/ms-playwright` (else
`~/.local/state/rBrowser/ms-playwright`). WebKit needs its own system libraries, which rBrowser
does not check: Playwright's `install-deps webkit` installs them. Settings live in
`~/.config/rbrowser/`, logs and profiles in `~/.local/state/rBrowser/`.

**Updates.** Installed from the deb or rpm, the update notice shows the package manager's command
(`sudo apt update && sudo apt install --only-upgrade rbrowser`, `sudo dnf upgrade rbrowser`); the
archive does not replace itself - rBrowser says when a new release is out and offers its release
page (see [Updates](updates#package-managers-and-other-installations)).

**Not on Linux yet:** Firefox and WebKit inside the grid cells (their views open as windows of
their own), the right mouse button on a label strip, the middle-button pan of the canvas, the
title bar in rBrowser's theme, video recording.

## Open a project

```text
rbrowser.exe C:\work\my-site
rbrowser.exe --project \\wsl.localhost\Ubuntu\home\me\my-site http://localhost:5173
```

All commands and options: [Command line](cli).

- **No config yet.** A folder without `.rbrowser/config.json` opens its default views on the
  [canvas](layouts#canvas). Run
  `rbrowser init --url <your site>` in it, or **Find CSS breakpoints** (`⌘ B A`) in the window:
  the [breakpoint analyser](breakpoint-analyzer) reads your site's CSS and proposes
  breakpoints.
- **A project you have not trusted.** Until you trust a project, rBrowser shows its breakpoints
  and layout but blocks its flows, plugins, mocks and network overrides; a badge in the toolbar
  says so. **Trust this project** (`⌘ , G`) lifts the block. See
  [Workspace trust](workspace-trust).

`⌘` is the leader chord `Ctrl+Shift+Space`.

## Where rBrowser keeps its files

| What | Where | Portable mode |
| --- | --- | --- |
| Your settings and shortcuts | `%APPDATA%\rBrowser\settings.json` | `data\settings.json` |
| The projects you trust | `%APPDATA%\rBrowser\trust.json` | `data\trust.json` |
| Logs | `%LOCALAPPDATA%\rBrowser\logs` | `data\local\logs` |
| Browser profiles, one per project | `%LOCALAPPDATA%\rBrowser\profiles` | `data\local\profiles` |
| Instance files of the running windows | `%LOCALAPPDATA%\rBrowser\instances` | `data\local\instances` |
| Diagnostics ZIPs | `%LOCALAPPDATA%\rBrowser\diagnostics` | `data\local\diagnostics` |
| WebKit, Playwright's build (`engines.playwrightBrowsersPath` moves it) | `%LOCALAPPDATA%\rBrowser\ms-playwright` | the same; it does not move into `data\` |
| Downloaded tools *(planned)* | `%LOCALAPPDATA%\rBrowser\tools` | |
| Project config | `.rbrowser\` in the project | `.rbrowser\` in the project |

Nothing is sent anywhere. To report a problem, run `rbrowser diagnostics` (or **Create
diagnostics ZIP**, `⌘ , D`): it packs logs, crash dumps, versions and your config without
secrets into a ZIP you attach by hand.

## Building from source

rBrowser is cross-built from WSL2 with cargo-xwin: see [Building](building) for the
pinned versions and the commands.
`scripts/package-windows.sh` builds the ZIP into `artifacts/windows/`, and
`scripts/run-windows.sh --package` unpacks it into `%LOCALAPPDATA%\rbrowser-package\` and starts
it, as a tester would.
