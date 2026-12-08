# Keyboard shortcuts

Every function in rBrowser is a command, and every command has a keyboard shortcut. The
toolbar, the command palette, MCP and the keys all run the same commands. Every command also has
a menu way - the [main menu ≡](toolbar#the-main-menu), a toolbar button, the
[page's context menu](grid-and-views#the-pages-context-menu), a panel or Settings - so
nothing is reachable only by a shortcut.

## The leader key

On these pages **`⌘` stands for the leader `Ctrl+Shift+Space`** (not the Mac Command key). Press
it, let go, then type one or two keys: `⌘ V Z` is `Ctrl+Shift+Space`, then `V`, then `Z`. After
`⌘` rBrowser waits for the next key until you press one or cancel with **Escape**; **Leader
timeout** (`shortcuts.leaderTimeoutMs`, **Settings › Keyboard Shortcuts › Behaviour**) is `0` by
default, and a value from 1 to 10000 ms ends the chord by itself after that long. Pressing the
leader twice (`⌘ ⌘`) opens the [command palette](command-palette). While a chord is open,
the **which-key bar** covers the toolbar strip and lists the keys that can follow and what they
do; it disappears when the chord ends.

A chord always does something you can see. A switch such as `⌘ D C` (Web Vitals badges) or
`⌘ D R` (resource readings) says its new state in the [status bar](toolbar#status-bar) with
a link to its setting, and the last readings stay, so switching the badges on shows them at once.
A plugin command that opens no panel reports *<command>: done* there, unless the plugin posted a
notice of its own (the colour picker names the colour it took), and a check command of the
`K` group (`⌘ K S`, `⌘ K A`, `⌘ K E` ...) opens the Findings panel with its result. A command
that fails names the error in the status bar.

The leader is caught before the page sees it, but only the leader and keys bound to a command:
everything else reaches the page, DevTools or Windows untouched.

| After `⌘` | Group | In 0.1 |
| --- | --- | --- |
| `B` | Breakpoints | `⌘ B A` analyse breakpoints, `⌘ B N` append the detected ones, `⌘ B 1`…`9` the active view to a detected CSS breakpoint |
| `L` | Layout | `⌘ L L` pick a layout preset, `⌘ L 1`…`9` preset 1-9, `⌘ L F` focus mode, `⌘ L ]`/`[` next/previous in focus mode, `⌘ L Z` zoom to fit |
| `S` | Sync | `⌘ S S` sync on/off |
| `E` | Environments | `⌘ E E` pick an environment, `⌘ E 1`…`9` environment 1-9 |
| `D` | DevTools & Debug | `⌘ D D` DevTools for the active view, `⌘ D V` DevTools for a view, `⌘ D W` change the dock |
| `O` | Overlays | - |
| `C` | Capture | - |
| `K` | Checks | - |
| `R` | Reload | `⌘ R R` reload all views, `⌘ R S` restart the Node sidecar, `⌘ R W` restart the WSL helper *(the app does not start the helper yet)* |
| `P` | Panels | - |
| `F` | Flows & Recorder | - |
| `V` | View | `⌘ V B`/`F` back/forward, `⌘ V A` address bar, `⌘ V N` navigate, `⌘ V Z`/`I`/`O` zoom, `⌘ V ]`/`[` next/previous view, `⌘ V C` colour scheme, `⌘ V M` reduced motion, `⌘ V E` emulation settings, `⌘ V R` reset the view's emulation, `⌘ V 1`…`9` breakpoint 1-9 for the active view, `⌘ V S` a free size for the active view, `⌘ V U` update engines (download WebKit), `⌘ V P` command palette |
| `X` | Plugins | `⌘ X L` list plugins, `⌘ X I` install, `⌘ X E`/`D` enable/disable, ... |
| `,` | Settings | `⌘ , ,` settings, `⌘ , K` shortcuts, `⌘ , R` reload config, `⌘ , D` diagnostics ZIP, `⌘ , F` open a project folder, `⌘ , B` set up a new project, `⌘ , P` recent project, `⌘ , T`/`G`/`V` show, grant or revoke workspace trust, `⌘ , A` About rBrowser |

The groups without a command yet fill up with later versions. A plugin's commands go to the
group its manifest names, `⌘ X` by default. A few of the later ones:

| Keys | Command | What it does |
| --- | --- | --- |
| `⌘ L 0` | `canvas.zoom.reset` | Canvas: the active view's page at 100 %; every view in sight is `⌘ L Z` ([Canvas](layouts#canvas)) |
| `⌘ L Plus` / `⌘ L -` | `canvas.zoom.in` / `canvas.zoom.out` | Canvas: one zoom step in or out |
| `⌘ K Q` | `checks.cancel` | Cancel the check run in progress ([Checks](checks#while-the-checks-run)) |
| `⌘ P Z` | `panels.dock.toggle` | Open the plugin panels, or fold them to their icon rail |
| `⌘ P X` | `panels.close` | Close the plugin panels: to the icon rail, or hidden as `panels.closeTo` says |
| `⌘ V 0` | `ui.theme.cycle` | rBrowser's own theme: system, light, dark in turn ([Toolbar](toolbar#theme-or-page-colour-scheme)) |
| `⌘ V =` | `ui.theme.set` | rBrowser's theme back to system (follow Windows) |
| `⌘ , H` | `app.open_link` | Open the handbook: in the active view when **Open links in** (`ui.openLinksIn`) says `activeView`, else in your browser |

## Breakpoints for the active view

The active view is the one with the focus or the one whose label you clicked last. These keys
change only its size and emulation; the page does not reload and sync stays on. The label strip
names the new breakpoint and size for a moment.

| Keys | Action |
| --- | --- |
| `Ctrl+Shift+1` … `Ctrl+Shift+9` (also `⌘ V 1` … `9`) | Breakpoint 1-9, in the order of the config |
| `⌘ ]` / `⌘ [` | Next / previous breakpoint by width, round at the ends |
| `⌘ .` / `⌘ -` | One pixel wider / narrower (test 767 ↔ 768) |
| `⌘ 0` | Back to the breakpoint of the view's cell |
| `⌘ B 1` … `⌘ B 9` | A CSS breakpoint the [analyser](breakpoint-analyzer) found, by width, also one that is not in the config |
| `⌘ V S` | Type a size: `500x800`, or `500x800@2` with a pixel ratio |

`Ctrl+Shift+<digit>` is one of the few direct shortcuts: browsers, DevTools and Windows leave it
free. A breakpoint can also have a key of its own, `"shortcut": "Ctrl+Shift+F9"` in the config;
a key that is reserved, malformed, a leader chord, taken by a command or claimed by two
breakpoints is not used, and a notice in the status line says why. The quick pick on the label
strip and the new-view modifier are on [Grid and views](grid-and-views#change-the-size-of-a-view).

## Changing a key

Your keys are stored in `%APPDATA%\rBrowser\settings.json` (`shortcuts.bindings`); the editor
under **Settings › Keyboard Shortcuts** (`⌘ , K`, see [Settings](settings-window)) records a
key, removes or resets one, and imports or exports them as JSON; it lists the commands in one tab
per leader group. A key that cannot be used is refused with the reason, and an
entry for a command that is not loaded yet (a plugin switched off) is kept for later.

## Keys rBrowser never takes

So that the pages you test and your keyboard keep working, rBrowser refuses shortcuts that belong
to someone else; the full list with the reasons is at the end of
[every command](keyboard-shortcuts#reserved-combinations):

- browser keys such as `Ctrl+T`, `Ctrl+L`, `F5`, `F12`, `Ctrl+Shift+I`;
- DevTools keys;
- text editing (`Ctrl+A/C/V/X/Z/Y`, `Ctrl+Shift+←` …) and Windows keys (`Win+…`, `Alt+Tab`);
- `Alt+<letter>`, which pages use as `accesskey`;
- `Ctrl+Alt+<key>`, which is AltGr on German, French and Spanish keyboards (`@`, `€`, `{`, `}` …);
- on Linux, the desktop's keys as well: `Super` with any key, `Alt+F1` to `Alt+F10`, `Ctrl` with
  any function key (KDE's and Xfce's desktop and workspace keys among them), `Ctrl+Alt+T`,
  `Ctrl+Alt+L`.

The editor names the reason when it refuses a key, for example *"Browser: new tab"* for
`Ctrl+T`. One reserved key has an exception in one place: `Ctrl+0` (the browser's zoom reset)
sets the [canvas](layouts#canvas) to 100 % while the keyboard focus is on the canvas
board; in a view, the shell and DevTools it stays the page's. A third-party plugin whose default key is taken or reserved gets no key; its command
stays reachable through the leader.

While the DevTools have the focus, rBrowser's keys stay off and every key reaches DevTools
(`shortcuts.disableInDevtools`, on by default); switch it off to keep the leader in DevTools.
