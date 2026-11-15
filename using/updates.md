# Updates

> **Prepared, not active.** Self-update and code signing are built into the code base but switched
> off in every build the team gets. They are switched on with the public release *(planned, 1.1)*.

## How you update today

rBrowser does not update itself yet. A new version comes as a new ZIP from the
[releases](https://github.com/degoya/rBrowser/releases):

1. Close rBrowser.
2. Unpack the new ZIP over the old folder, or into a new one.
3. Start it. Your settings, projects, logs and browser profiles live in `%LOCALAPPDATA%\rBrowser`
   and `%APPDATA%\rBrowser` (or in `data\` beside `rbrowser.exe` in
   [portable mode](installation#portable-mode)), so they stay.

**Settings › About** (`⌘ , A`) shows the version you run.

## The old-engine notice

The built-in Chromium does not update by itself either. When it is **older than six weeks**,
rBrowser shows a notice at start-up, so you know to get a newer package; **Warn about an old
browser engine** (`updates.cefAgeWarning`, on) switches the notice off.

## Self-update (prepared)

The settings under **Settings › General › Updates** are there, but **locked** with a note while
the build carries no self-update - which is every build today:

| Setting | Default | What it will do |
| --- | --- | --- |
| **Self-update** (`updates.enabled`) | off | Let rBrowser update itself from signed releases |
| **Update channel** (`updates.channel`) | `stable` | Stable releases or pre-releases |
| **Check for updates** (`updates.check`) | off | Look for a newer version at every start |
| **Install updates automatically** (`updates.autoInstall`) | off | Install a downloaded update when rBrowser quits |

A build without the feature contains no update code and makes no request to any update address.
When it is switched on, an update is only installed when its signature checks out against the key
built into rBrowser, and the old version is kept until the new one has started. None of these
settings can be changed by an AI agent over MCP.

## Code signing (prepared)

The builds are unsigned, so Windows SmartScreen asks once per file
([Installation › Windows SmartScreen](installation#windows-smartscreen)). The
packaging can already sign `rbrowser.exe`, `rbrowser.dll` and the CEF libraries with an
Authenticode certificate, SHA-256 with a timestamp; it is switched on together with the public
release.
