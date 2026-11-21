# Hot reload

Save a file and every view reloads - within about a second, in every breakpoint at once. A
stylesheet or an image is **swapped in place** instead: the page is not reloaded, so its
JavaScript state, scroll position and form values stay.

## What happens on a change

rBrowser watches the project folder, or only the files that match **Watched files**
(`reload.watch`, glob patterns relative to the project). Changes are collected for **Reload delay**
(`reload.debounceMs`, 200 ms) after the last one, then:

| The batch holds | What happens (`reload.mode` `auto`) |
| --- | --- |
| Only stylesheets (`.css`) and images | Every view swaps the changed stylesheets and images: `<link>` sheets, `<img>`, `srcset` and CSS `url()` - matched by file name, so `src/styles/app.css` finds `/assets/app.css?v=3` |
| Anything else | Every view reloads |

**Reload mode** (`reload.mode`) chooses: `auto` (above), `full` (always reload the whole page) or
`manual` (reload only on command).

### Pages with their own HMR

A Vite or webpack dev server reloads its pages itself (hot module replacement). With **Respect the
dev server's HMR** (`reload.respectHmr`, on), rBrowser leaves a page that runs an HMR client to
it, so a change to a `.vue` file does not cause an extra full reload.

## Commands

| Keys | Command | What it does |
| --- | --- | --- |
| `⌘ R R` | `reload.all` | Reload all views (also the toolbar's reload button; Shift+click bypasses the cache) |
| `⌘ R C` | `reload.css_only` | Swap every stylesheet now, without a reload: JS state and form values stay |
| `⌘ R P` | `reload.toggle_pause` | Pause hot reload, or resume it; the status bar says *Hot reload paused* or *Hot reload resumed* (with the watch state when it is not plain watching) |

rBrowser takes neither `F5` nor `Ctrl+R`: both are reserved for the page. From the command line,
`rbrowser --reload` reloads the views of the running project. An AI agent uses `reload`, with
`mode: "css"` for the stylesheet swap.

## Ignored files

Changes to these never reload, in this order:

1. The built-in list: `node_modules/`, `.git/`, hidden folders (`.*/`), editor swap and backup
   files (`*.swp`, `*.swx`, `*~`, `.#*`, `4913`).
2. **Ignored files** (`reload.ignore`) from the project config.
3. The lines of `.rbrowser/ignore` - gitignore syntax, `!` included, so a line can bring back
   what the lines above left out.

## Projects inside WSL

File events from a `\\wsl.localhost\...` folder do not reach Windows reliably. For a project inside
WSL, rBrowser runs its small Linux helper, `rbrowser-wsl watch`, inside the distribution and gets
the changes from inotify there (see [WSL setup](wsl-setup#the-wsl-helper)). The
helper ships in the Windows package beside `rbrowser.exe`; you install nothing inside WSL.
**Helper path** (`wsl.helperPath`) names another copy, for example when your distribution mounts
the Windows drives without the right to run programs from them.

If the helper cannot start, rBrowser falls back to **polling**. **Restart the WSL helper**
(`⌘ R W`, `wsl.restart_helper`) tries the helper again, also after polling has taken over.

**Polling fallback** (`reload.pollingFallback`, a user setting, off) polls every project instead
of using file events, every **Polling interval** (`reload.pollIntervalMs`, 1000 ms, at least 250).

## Interval reload

A page no file watch can see - a staging server - can reload on a timer: **Interval reload**
(`reload.intervalSec`, 0 = off) reloads every view this often; an environment can set its own
interval in the config. Typing in a view pauses it for **Interval pause after input**
(`reload.intervalPauseSec`, 10 s), so a half-filled form is not lost.

All settings are under **Settings › Reload & Files**; the full list is
[Settings reference](settings), section Reload & Files.
