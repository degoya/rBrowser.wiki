# Command line

```text
rbrowser [options] [URL|DIR]...
rbrowser open [options] [URL|DIR]...
rbrowser init [--url <URL>] [--yes] [--project <DIR>]
rbrowser diagnostics [--out <ZIP>] [--project <DIR>]
```

Without a command, `rbrowser` does the same as `rbrowser open`.

## In PowerShell and cmd: `rbrowser`, not `rbrowser.exe`

`rbrowser.exe` is a window program: PowerShell and cmd neither wait for it nor show what it
prints. The package therefore carries a console twin, **`rbrowser.com`**, and a bare `rbrowser`
finds it first. It starts `rbrowser.exe` with your arguments, shows its output, lets `init` ask
on the terminal and ends with its exit code.

```powershell
cd C:\Tools\rbrowser-<version>-windows-x64
.\rbrowser init --url https://example.com
.\rbrowser --help
```

PowerShell needs `.\` in the app folder; cmd does not. Put the folder on your `PATH` to type
`rbrowser ...` anywhere (see [Installation](installation#from-a-terminal)).

- **Commands wait, the window does not.** `init`, `diagnostics`, `--help`, `--version`,
  `--reload`, a hand-over to the running rBrowser and every error end in the terminal with their
  exit code. A call that opens the window gives the prompt back as soon as the window opens
  (exit code 0); closing the terminal later leaves the window open.
- **`rbrowser.exe` straight from a shell** prints to that console too, but after the shell's
  prompt, because the shell does not wait; it never asks there, so `init` needs `--yes`.
- **From WSL** through interop, call `rbrowser.com` the same way: `/mnt/c/Tools/.../rbrowser.com init`.

## Options

| Option | What it does |
| --- | --- |
| `--project <DIR>` | The project folder, the one that holds `.rbrowser/config.json`. Without it, rBrowser takes a folder argument, else looks from the current folder upwards. |
| `--url <URL>` | Loads this URL instead of the project's `startUrl`, the same as passing the URL as an argument. Write it before a command (`rbrowser --url ...`); `init` has a `--url` of its own. |
| `--reload` | Reloads every view of the project's running rBrowser, for example at the end of a build script. When none runs, it prints a message and ends with exit code 3. It takes no URL. |
| `--background` | Opens the window, or hands the URL to the running window, without taking the focus. |
| `--install-all-bundled-plugins` | Installs every plugin that ships with rBrowser at this start, not only the chosen ones - for a team rollout or a test machine. See [Plugins](plugins#which-plugins-are-installed). |
| `--no-sandbox` | Runs this start without Chromium's sandbox, for a machine where it does not start. **Settings › Engines › Chromium/CEF › Chromium sandbox** switches it off for good. |
| `--dev-mcp` | For developers and coding agents testing rBrowser itself: switches the [MCP server](mcp) on for this run only. Accepted only when rBrowser runs from the development copy `%LOCALAPPDATA%\rbrowser-dev` in [portable mode](installation#portable-mode) with a project below `tests/fixtures/` of an rBrowser source checkout; refused otherwise with exit code 2. It writes no setting and grants no [workspace trust](workspace-trust). |
| `--version` (`-V`) | Prints the version, the commit and the build time. |
| `--help` (`-h`) | Lists the options, the commands and the exit codes. |

## `rbrowser open`

```text
rbrowser open [--project <DIR>] [URL|DIR]...
rbrowser C:\work\my-site http://localhost:5173/a
rbrowser --project . localhost:5173
```

Opens a project and loads the URL in every view.

- **A folder or a URL.** An argument that starts with `.`, `/`, `\` or a drive (`C:\`) is the
  project folder; anything else is a URL. Give at most one project folder (`--project` counts).
- **Which project.** `--project`, else the folder argument, else the first folder from the
  current one upwards that holds `.rbrowser/config.json`. When none is found, rBrowser opens with
  its default views on the [canvas](layouts#canvas), or with your newest recent project
  when **Open the last project** is on (see
  [Recent projects](#recent-projects)).
- **URLs.** Only `http`, `https` and `file` URLs are opened; anything else ends with exit code 2.
  A URL without a scheme is completed: `http://` for `localhost`, `*.localhost`, `*.test` and IP
  addresses, `https://` otherwise. Every view shows one page, so with several URLs only the first
  is loaded, and rBrowser says so.
- **Browser profile.** Each project gets a profile of its own, so two windows on two projects
  never share cookies or a cache.

## `rbrowser init`

```text
rbrowser init [--url <URL>] [--yes]
rbrowser init --url http://localhost:5173 --yes
rbrowser init --url file:///C:/work/my-site/index.html
```

Writes `.rbrowser/config.json` and `.rbrowser/.gitignore` into the project folder: `--project`,
else the current folder. No rBrowser window needs to run.

- **The breakpoints** are the [breakpoint analyser](breakpoint-analyzer)'s proposal for
  the site: it reads the `@media` rules of the page at `--url` and its stylesheets. `--url` also
  becomes the config's `startUrl`. A `file:///` URL analyses a static site on disk.
- **The fallback.** Without a URL, or when the analyser has no proposal, `init` writes a mobile
  view (393 × 852) and a desktop view (1440 × 900) and says why.
- **Asking first.** `init` lists the views it proposes - id, width × height (or the device that
  sizes the view) and where they come from (`analyser` or `default`) - and asks
  `Write .rbrowser\config.json? [y/N]`; only `y` or `yes` writes. `--yes` (`-y`) writes without
  asking; without a terminal (a script, a pipe, or `rbrowser.exe` started straight from a shell),
  `init` needs `--yes` and otherwise ends with exit code 7.

  ```text
  PS C:\work\my-site> rbrowser init --url https://example.com
  rbrowser init: 3 views for https://example.com/:
    sm             640 x 900            analyser
    md             768 x 1024           analyser
    lg             1024 x 768           analyser
  Write .rbrowser\config.json? [y/N] y
  C:\work\my-site\.rbrowser\config.json
  ```
- **Never over a config.** When the project has a `config.json` already, `init` writes nothing
  and ends with exit code 5. Edit that file, or delete it first.
- `.rbrowser/.gitignore` keeps `config.local.json`, the migration backups and `out/` out of the
  repository. An existing `.gitignore` is left as it is.
- On success `init` prints the path of the new config.

## Paths and WSL

- **Windows paths** (`C:\work\my-site`, `.\my-site`) and the WSL share
  (`\\wsl.localhost\<distro>\home\me\my-site`) work as they are.
- **From WSL**, when you start `rbrowser.exe` from a Linux shell through interop, a Linux path
  is translated: `/home/me/my-site` becomes `\\wsl.localhost\<distro>\home\me\my-site`, and
  `/mnt/c/work/my-site` becomes `C:\work\my-site`. A drive path is read under the distribution's
  `[automount] root` (`/etc/wsl.conf`, `/mnt` by default): with `root = /win/`,
  `/win/c/work/my-site` becomes `C:\work\my-site`. rBrowser takes the distribution from the
  current folder; when it cannot tell, it asks for a Windows path (exit code 2).
- `rbrowser.exe` itself must not live on the WSL share: started from there it ends with exit
  code 2. Copy it to a Windows folder. See [WSL setup](wsl-setup).

## One window per project

Each project runs in one rBrowser process.

- **A second call for the same project** hands its URL and flags (`--background`, `--reload`) to
  the running rBrowser and ends with exit code 0. The running window loads the URL and comes to
  the front, unless you passed `--background` or switched off **Take the focus when opening**.
- **Another project** starts an rBrowser of its own.
- **How the hand-over works.** The running rBrowser writes an instance file
  `%LOCALAPPDATA%\rBrowser\instances\<hash>.json`. It names a named pipe that only your Windows
  user can open, from this machine only, and a random nonce that every call has to present. The
  running rBrowser checks each call: known requests only, the nonce, `http`, `https` and `file`
  URLs only, at most 16 URLs. A file left behind by a crash does no harm: the next call finds
  nobody listening and starts a new rBrowser.

## Recent projects

Every project you open moves to the front of **Settings › General › Recent projects**
(`recentProjects`, at most 10, newest first).

| Setting | Default | What it does |
| --- | --- | --- |
| **General › Start behaviour › Open the last project** (`startup.openLastProject`) | off | Started without a project (and none found upwards), open the newest recent project that still has its config. |
| **General › Start behaviour › Take the focus when opening** (`startup.focusOnOpen`) | on | The window comes to the front when a project opens or another call hands it a URL. `--background` overrides it for one call. |
| **General › Start behaviour › When the project opens** (`startup.restore`) | start URL | `last`: every view opens the page it showed when rBrowser closed - a page under an environment as its path in the environment in effect - and a decoupled view is decoupled again; a URL on the command line wins. The pages are kept per view in the project's profile only (on close and every 15 s; a view showing no page keeps its last one), never in the project's files, the logs or the diagnostics ZIP. **Open the pages of the last session** (`views.restore_last`, `⌘ R L`, `≡` › View) and MCP `views_restore_last` open them at any time. |

The command **Open a recent project** (`project.open_recent`, `⌘ , P`) opens the newest recent
project other than the one in this window. Like a call from the command line, it starts an
rBrowser for that project, or hands over to the one already running. A project that has lost
its `.rbrowser/config.json` is not opened. Picking another entry from the list in the UI comes
later.

## Exit codes

| Code | Meaning |
| --- | --- |
| `0` | Done: the window was closed (through `rbrowser.com`: the window opened), the call was handed to the project's running rBrowser, or `init` wrote the config. |
| `1` | Something failed: the browser did not start, a file could not be written. |
| `2` | The command line is wrong (an unknown option, more than one project folder, a URL that is not `http`, `https` or `file`, `--reload` with a URL, a Linux path whose distribution is unknown, `--dev-mcp` outside the development copy and its test projects), or `rbrowser.exe` was started from the WSL share. |
| `3` | `--reload`: no rBrowser runs for the project. |
| `4` | The project folder does not exist, or `--reload` found no project. |
| `5` | `init`: the project has a config already. |
| `6` | The running rBrowser of the project refused the call or did not answer. |
| `7` | `init`: not confirmed (no `--yes`, and no `y` on the terminal). |

`rbrowser --help` lists the same table.

## `rbrowser diagnostics [--out <ZIP>]`

Writes a ZIP for a bug report and prints its path. **Nothing is sent anywhere**; you attach the
file yourself.

| In the ZIP | Holds |
| --- | --- |
| `logs/` | rBrowser's log files, whole, and the last 5 MiB of each of Chromium's logs (`cef.log`, `cef.1.log`, ...), whose first line says how much was left out |
| `crashdumps/` | The newest crash dumps (how many: **Settings › Advanced › Diagnostics**) |
| `versions.json` | rBrowser, CEF and Chromium, Firefox, Node and Playwright where found, the operating system |
| `config.effective.json` | The project config in effect, with header values and other secrets masked (`***`) |
| `plugins.json` | The plugins, their versions and state |

- Without `--out` the ZIP goes to `%LOCALAPPDATA%\rBrowser\diagnostics\` with the time in its
  name. An existing file is never overwritten.
- `--project <DIR>` picks the project whose config goes into the ZIP.
- Inside rBrowser the same is **Save diagnostics…** (Settings › Advanced › Diagnostics, Settings ›
  About) or the command **Create diagnostics ZIP** (`⌘ , D`): the Save dialog asks where, the
  Desktop proposed; the settings then offer **Show in folder**. The MCP tool `diagnostics` asks
  nothing: it writes into the folder above (`out` names the file there).

See [FAQ: reporting a bug](faq#reporting-a-bug).

## Commands for the running rBrowser

These hand their work to the project's running rBrowser and wait for it; without one they end with
exit code 3.

| Command | What it does | Page |
| --- | --- | --- |
| `rbrowser mcp [--project <DIR>]` | The stdio front end of the MCP server, for AI clients; it runs from the program folder. `rbrowser-mcp mcp [--project <DIR>]`, the MCP bridge in every package (on Windows rBrowser's copy in `%LOCALAPPDATA%\rBrowser\mcp-bridge\`), does the same without holding the program folder | [Set up MCP](mcp-setup) |
| `rbrowser screenshot [--views ...] [--full \| --element <sel> \| --overview] [--delay <s>] [--out <DIR>] [--json]` | Screenshots of the views | [Screenshots](screenshots) |
| `rbrowser flow list [--json]` | The flows of the project and whether they may run | [Flows](playwright-flows) |
| `rbrowser flow run <name> [--views ...] [--json]` | Runs a flow in the views; exit code 1 when a view failed | [Flows](playwright-flows) |

`⌘` is the leader chord `Ctrl+Shift+Space`.
