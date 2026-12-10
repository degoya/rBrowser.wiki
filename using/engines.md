# Engines

rBrowser shows your site in three engines. Which versions you have is on **Settings › About**
(`⌘ , A`, see [About and licences](about)).

| Engine | What it is | Where it runs |
| --- | --- | --- |
| **Chromium** | The Chromium of the bundled CEF runtime | Every view of the grid |
| **Firefox** | Your installed Firefox, driven over WebDriver BiDi with a profile of its own | Windows of their own, kept in sync |
| **WebKit** | Playwright's WebKit build - close to Safari's engine, but **not Safari** | Windows of their own, kept in sync, labelled "WebKit (not Safari)" |

A breakpoint chooses its engine in the config: `"engine": "firefox"` or `"engine": "webkit"`
(`chromium` when absent):

```json
"breakpoints": [
  { "id": "mobile", "device": "iphone-15" },
  { "id": "mobile-webkit", "device": "iphone-15", "engine": "webkit" },
  { "id": "desktop-firefox", "width": 1440, "height": 900, "engine": "firefox" }
]
```

## Chromium

Chromium comes with rBrowser; you install nothing. It follows Chromium's releases through new
rBrowser packages, and rBrowser warns at start-up when its build is older than six weeks
(**Settings › General › Updates**). The views run in Chromium's sandbox; see
[Grid and views](grid-and-views#sandbox) for the rare machine where it does not start.
Unpacked Chrome extensions load into the Chromium views: see [Chrome extensions](extensions).

To play H.264, AAC or HEVC, you can let rBrowser run on a CEF you built yourself with those
codecs: see [Own CEF runtime](own-cef-runtime).

## External windows: in the cell

Firefox and WebKit cannot be embedded in rBrowser's process like Chromium, so each of their views
runs in a **window of its own**, placed beside the main window (**Window placement**,
`engines.external.placement`: `beside`, `monitor:<n>`, or `remember` - where the breakpoint's
Firefox or Safari window was left, also after a restart of rBrowser, kept per project; a WebKit
window cannot be placed). A Firefox or Safari window you moved by hand reopens where you left it
when its view restarts. A new window always lands on a monitor.

**Experimental, off by default:** with **Views in their cells** (`engines.external.embed`) on,
that window **sits in the view's grid cell** like a Chromium view: rBrowser makes the main window
its owner, takes its frame, title bar and taskbar entry away - Firefox gets a profile without
tabs and address bar, the WebKit shell loses its menu bar and toolbar - and keeps the window over
the cell through every layout, move, resize, minimise, restore, mode switch and canvas pan; a
cell reaching outside the grid area is clipped. The cell behaves like a Chromium cell: label
strip, engine badge (**in its cell**), active on a click, and the page is shown at the
**breakpoint's width scaled to the cell**; a zoomed cell changes the factor, and screenshots stay
breakpoint-sized. Keys pressed inside the engine window go to the page, not to rBrowser's
shortcuts. While the window starts, and when embedding fails (the log names the reason), the cell
shows Chromium's rendering underneath.

- **Firefox renders every view at one factor** - the smallest of its cells' - because Firefox
  scales a window only through its profile; a wider cell shows its page smaller than the cell,
  and a changed factor **restarts Firefox** with its pages. WebKit scales per view: a changed
  factor opens a new window, bound to its cell again. Every WebKit view runs in a process of its
  own, so each window is tied to its view.
- `⌘ V D` (*Arrange external windows*) shows every such view as a window of its own beside the
  main window again, *Pop out* (`⌘ V X`) one of them; *Pop in* (`⌘ V V`) puts one back into its
  cell. MCP's `views_list` answers `embedded: true|false`.
- A cell's new size is applied once it has rested for 300 ms, so dragging the window edge
  restarts nothing on the way. WebKit reports the cell's factor as `devicePixelRatio`; the
  emulation report marks the breakpoint's DPR as approximated.
- **Scale the page to the cell** (`engines.external.scaleToCell`, on) switches the scaling off:
  the window then shows the page at 100 %, cut to the cell.
- The setting stays off until the embedding is accepted on Windows.

The view's cell shows a **tile** with the engine, its state and the buttons **Show window** and
**Restart** (**Show external views in the grid**, `engines.external.showTiles`).
The view's [engine badge](grid-and-views#the-active-view) names the window's state as
well - `Firefox · engine stopped`, `WebKit · window closed`, the reason in the tooltip; the badge's
menu then starts with **Restart** (a stopped engine), **Open again** (a closed window) or **Show
window** (a window of its own) (**Engine window state in the engine badge**,
`ui.cellLabel.engineStatus`, Layout › Grid, on). With the engine badge hidden (`ui.engineBadge`)
the state stands in the label strip on its own (`Firefox: engine stopped`) and a click on it does
the same.

- **One window per view.** The window stays across layout modes, presets and config reloads as
  long as the view's breakpoint and engine stay; focus mode closes it with the view and opens it
  once again on the way back. A view whose breakpoint moves to another engine closes its window
  before the new one opens. Every start is logged with its reason (new view, engine changed,
  crashed, reopened by user), so a diagnostics ZIP shows why a window opened.
- **Closing a window by hand keeps it closed.** The tile says **window closed** with **Open
  again**; **Restart an external engine** (`⌘ R E`) or the MCP tool `engine_restart` opens it
  again with its last page. Firefox quitting with its last window counts as closed, too. MCP's
  `views_list` answers `externalWindow: open` or `closed` per external view.
- **A crash restarts the window** with its last page, at most three times in a row, while
  **Restart after a crash** (`engines.external.restartOnCrash`, on) is on; off leaves the tile at **engine stopped** with **Restart**. A start that fails
  names its reason at the tile, with **Restart**; nothing retries on its own.
- **A view that failed to start says why** in its label strip - *Firefox: failed: <reason>*, cut
  to 48 characters, the whole reason in the tooltip. A click on that piece, or **Retry** in the
  engine badge menu, starts it again.
- **Engine settings apply at once.** A change under **Settings › Engines** - Android devices,
  the external windows, Firefox, WebKit, Safari, iOS - reaches the engines without a restart of
  rBrowser; a change of another setting restarts no running window.
- `⌘ V W` brings the external windows to the front.
- The windows close with rBrowser.

They take part in [sync](sync) like the grid's views: they follow navigation, scrolling,
clicks, keys and text, and with **Firefox leads the sync too** (`engines.firefox.syncSource`) and
**Sync from WebKit windows** (`engines.webkit.syncSource`), both on, a click in such a window
makes it the active view the others follow. A view whose engine cannot emulate a field of its
breakpoint is marked **not emulable** at the tile, with the fields; MCP's `views_list` lists them as
`unsupported`.

## Firefox

rBrowser uses the Firefox installed on your machine (version 140 or newer) and finds it by itself;
**Firefox path** (`engines.firefox.path`) points it at another one. `⌘ R F` starts or stops the
Firefox windows.

**Which Firefox.** rBrowser finds every installed edition - release, ESR, Developer Edition and
Nightly - with its version (read from `application.ini`, Firefox is not started for it): the
registry's App Paths entry, the Mozilla Firefox folder under Program Files, Program Files (x86)
and the local app data, the registry's uninstall entries, then the folders of the other editions.
While the **Firefox path** field is empty it shows *Found: <path>* - the installation an empty
field starts, the first of that order - and, when several are installed, lists them as
*<edition> <version> - <path>* to pick from (the choice writes the path; empty keeps the first).
Without any it says *Not found* and leaves you **Browse**; a path you set that no longer exists is
marked under the field. The window shows the list as of its last opening: rBrowser enumerates
in the background, never while you wait. `engines_list` (MCP) and `rbrowser engines firefox
--list [--json]` print the same list.

**Which engine a view runs.** Every view's label strip ends in an **engine badge** - Chromium,
Firefox or WebKit - and a click on it opens a menu to switch that view's engine
([Grid and views](grid-and-views)). An engine that cannot run (Firefox not
found, WebKit not downloaded) is dimmed with the reason.

- **Its own profile.** rBrowser never touches your personal profile. It makes one per project in
  its local data folder - never inside the project, where a cloned repository could plant
  settings, certificates or extensions (**Profile folder**, `engines.firefox.profileDir`).
- **What Firefox cannot emulate per view:** touch, reduced motion and most media features, network
  throttling, safe areas, text scale and CPU throttling; the mobile mode is approximated by user
  agent and viewport, `navigator.platform` stays the host's. Geolocation, time zone and offline
  work where the installed Firefox supports them. **Extra Firefox prefs**
  (`engines.firefox.extraPrefs`) sets profile-wide prefs for the rest, such as
  `ui.prefersReducedMotion: 1`.
- **No page API** and no message bus in Firefox windows yet.
- rBrowser talks to Firefox over a WebDriver BiDi port on `127.0.0.1`. That port has no token of
  its own: another program of yours on the same machine could reach it while the windows are
  open.

## WebKit

WebKit is not in the package; you download it once:

1. Run **Update engines (download WebKit)**: `⌘ V U`, or from the command palette.
2. rBrowser downloads the WebKit build that its bundled Playwright names into
   `%LOCALAPPDATA%\rBrowser\ms-playwright` on Windows and
   `$XDG_STATE_HOME/rBrowser/ms-playwright` (else `~/.local/state/rBrowser/ms-playwright`) on
   Linux and macOS. The status bar shows the progress in steps of a quarter; a second run says it is
   installed already.

**Settings › Engines › WebKit/Playwright › Playwright browsers folder**
(`engines.playwrightBrowsersPath`) chooses another folder - an absolute path; MCP cannot change
it. An AI agent cannot start the download either: it fetches programs from the network, so only
you run it.

The download comes over HTTPS from Playwright's servers and is checked against a **SHA-256 pin**
of the exact build that ships with rBrowser; a different archive is thrown away.

`⌘ V K` switches the WebKit windows on and off (**WebKit windows**, `engines.webkit.enabled`; off,
those breakpoints stay in Chromium). Without the download, a WebKit view says "WebKit not
installed" and offers **Update engines**. WebKit cannot emulate `navigator.platform`, some media
features (reduced data, reduced transparency, colour gamut), network throttling, safe areas, text
scale and CPU throttling; a change of the time zone recreates the view's context.

On macOS, **Update engines** downloads the WebKit build for your Mac (macOS 14 or newer, Intel or
Apple silicon), checked against its own SHA-256 pin.
Each WebKit view on macOS stays a window of its own: macOS does not let rBrowser show another
app's window inside its cell, and the cell's tooltip says so. The engine menu lists **WebKit
(Playwright)** and **Safari** as two engines: WebKit is Playwright's build, not Safari.

On Linux x64, **Update engines** downloads the build Playwright makes for your distribution
(Ubuntu 22.04, 24.04 or 26.04 and their derivatives, Debian 12 or 13; any other distribution takes
the Ubuntu 24.04 build), each checked against its own SHA-256 pin. WebKit needs its system
libraries, which rBrowser does not check: Playwright's `install-deps webkit` installs them. Each
WebKit view on Linux is a window of its own.

## Android devices

With **Settings › Engines › Android devices** switched on - at once, no restart needed - **Add an
Android device as a view** (`⌘ V ;`, or ≡ › **Devices & engines › Add Android device ›** and the
end of the toolbar's **+** menu, [Devices and engines](toolbar#devices-and-engines)) adds Chrome on a USB-connected Android device to the grid at the device's own size. The
device follows the grid's navigations, and screenshots work on it. rBrowser uses an installed
`adb` - from **ADB path** (`engines.android.adbPath`), `PATH`, `ANDROID_HOME`, `ANDROID_SDK_ROOT`
or the usual SDK folders; without one, **Tools: download adb** (`⌘ X S`) shows a bar with the
version, size, source and licence of Google's Platform Tools and a link to Google's terms, and
downloads them only after **Accept and download**; Cancel or Escape downloads nothing. The menu row
**Download adb** (≡ › Devices & engines) does the same. The device's DevTools port is
forwarded to `127.0.0.1` only, and MCP lists the devices with `android_devices`. The device's own
image in the cell and replaying clicks and keys on the device are still to come.

### A dev server on localhost

On the device, `localhost` is the device itself. So that a view can load the dev server on your
computer, **Reach localhost from the device** (`engines.android.reverseLocalhost`, Settings ›
Engines › Android devices, on) has rBrowser run `adb reverse` when an Android view loads an address on
`localhost`, `127.0.0.1` or `[::1]` - before the page loads, on opening, navigating, a history step
and a reload. The reverse covers exactly the port of the address the view loads now (80 or 443
when the address names none), `tcp:<port>` to `tcp:<port>`, never a range; a view that moves on
to another address gives the old port back, and two views of one port share it.

While the reverse stands, **any app on the device can reach that one port** of your computer.
rBrowser removes it when no view needs it any more - the view closes, moves to another address,
Android or the setting is switched off - and when rBrowser quits. A reverse that another tool set
up is never changed or removed. After a crash, a reverse rBrowser set can stay until the device
reconnects; remove it yourself with `adb reverse --remove tcp:<port>` (`adb reverse --list` shows
what stands). A page the device navigates to on its own gets its reverse with the next reload.

With the setting off, a view that loads a loopback address says once per port that the device
cannot reach it, with **Open the setting**; use your computer's network address instead, or
switch the setting on and reload the view.

### Connect a device

Once per device and computer:

1. **Developer options** on the phone: *Settings › About phone › Software information*, tap
   **Build number** seven times.
2. **USB debugging** on: *Settings › Developer options › USB debugging*.
3. **Samsung:** switch **Auto Blocker** off (*Settings › Security and privacy › Auto Blocker*). While
   it is on, it blocks commands over USB and USB debugging does not reach the computer.
4. **Windows driver:** with the phone plugged in, Device Manager must list an *ADB Interface*
   (Samsung: *SAMSUNG Android Phone › SAMSUNG Android ADB Interface*). If the phone shows only under
   *Portable Devices*, install the maker's USB driver - Samsung's *Android USB Driver for Windows*,
   for Pixel and most others Google's *USB Driver* (Android Studio's SDK Manager, *SDK Tools*).
5. **Cable and USB mode:** a data cable, not a charging-only one; in the phone's USB notification
   choose **File transfer** (not USB tethering).
6. Plug in and allow **USB debugging** when the phone asks - **Always allow from this computer**.
7. **Chrome** on the phone: open it once and keep the phone unlocked while the view starts.

Then **Add an Android device as a view**. If it is not found, check what adb sees in a terminal:
`adb devices -l` lists the phone as `device` when everything is in place; `unauthorized` means the
question on the phone was not confirmed; an empty list means Windows does not see the phone as an
ADB device (steps 2 to 5). `adb kill-server` restarts adb after a driver was installed.

**When no device is found**, the message names what brings one to adb: a cable that carries data
and the phone's USB mode **File transfer**, USB debugging on in the developer options with this
computer allowed, on Windows the phone maker's USB driver, and on a Samsung phone Auto Blocker
switched off - the steps above. In the menus the row **No device - how to connect…** opens this
section and **Try again** looks again. A device adb lists but that is not ready shows its state
there: *not authorized* (confirm USB debugging on the phone), *offline* or *no USB permission*.
For a bug report, set **Log level** (`logs.level`, Settings › Advanced) to `debug`: the log names
the adb in use, where it was found and its answer to `adb devices -l`.

## Safari (macOS)

On macOS a view can run in **Safari** (engine badge, `⌘ B E`, MCP `views_set_engine`). It opens the
installed Safari through `safaridriver` in a window of its own at the breakpoint's width, follows
navigation and scrolling and replays clicks, keys and text; it only follows, because Safari locks
input in automated windows. With remote automation off, the view's message names
`safaridriver --enable` and Develop › Allow Remote Automation. On Windows and Linux Safari is
greyed out in the badge menu with the reason, and in ≡ › Devices & engines with *(macOS only)*. Settings › Engines › Safari (macOS).

## iOS (macOS)

On macOS a view can run as **iOS**: Mobile Safari in the iOS Simulator when Xcode is installed,
otherwise on an iPhone or iPad on USB with Settings › Safari › Advanced › Remote Automation on.
Choose a simulator model or a device with `⌘ B I`, the engine badge menu or ≡ › Devices & engines
› **iOS simulators and devices…** (greyed with *(macOS only)* elsewhere); Settings › Engines ›
iOS (macOS) sets where iOS views run, the default model and the boot timeout. An iOS view shows the
device's own size (its width and pixel ratio are not emulated), follows the active view and
replays clicks as taps. MCP `ios_devices` lists the simulators and devices.

## The Node sidecar

WebKit, flows and Lighthouse run in Playwright, which needs Node. rBrowser therefore ships a
pinned **Node runtime** (`node\node.exe`; `node/bin/node` on Linux, in
`rBrowser.app/Contents/Resources` on macOS) and a small Node program, the **sidecar**
(`sidecar\`), and talks to it over its standard input and output - it opens no network port.
Chromium, Firefox, sync, MCP and screenshots work without it.

- **Started only when needed.** Nothing starts Node until a feature asks for it, such as the
  WebKit download. A session with Chromium alone never runs Node.
- **Restarted after a crash.** A request that was running ends with an error instead of hanging,
  and the next one starts the sidecar again after a growing delay. After five crashes or failed
  starts in a row rBrowser stops trying and says so; **Restart the Node sidecar** (`⌘ R S`)
  starts it again by hand.
- **A missing runtime is no crash.** When the Node runtime or the sidecar is missing from the
  package, the Node path is wrong, its major version does not match or there is no folder for the
  Playwright browsers, WebKit views, flows and Lighthouse name that cause on every try, with no
  delay and no crash count; a message about the Node path names **Settings › Engines › Node
  runtime**, and its **Setting** button opens it. Once the cause is fixed, the next request starts the sidecar - no
  **Restart the Node sidecar** needed.
- **Your own Node.** **Settings › Engines › Node runtime › Node runtime** (`engines.nodePath`)
  points rBrowser at another `node.exe`, an absolute path. It must have the major version
  rBrowser is built for; otherwise the message says *"Node 26 expected, 24.x found"*. Clear the
  setting to go back to the bundled runtime. rBrowser never falls back to a `node` on your
  `PATH`.
- **Timeout.** **Node request timeout** (`engines.nodeRpcTimeoutMs`, 30 s by default) is how
  long a request waits for its answer.
- **Changes apply without a restart of rBrowser:** the timeout at once, a new Node path or
  browsers folder at the sidecar's next start - run **Restart the Node sidecar** (`⌘ R S`) to
  apply them now.
- **A clean environment.** Node and Playwright get only the environment variables they need.
  Variables that could load code, switch off certificate checks or redirect the download -
  `NODE_OPTIONS`, `NODE_TLS_REJECT_UNAUTHORIZED`, `PLAYWRIGHT_DOWNLOAD_HOST`, proxy variables
  and the like - never reach them.

The sidecar's messages go into rBrowser's log, with secrets masked, and the diagnostics ZIP
(`⌘ , D`) names its Node and Playwright versions when it runs.

## Compare the engines

**Compare the engines at this breakpoint** (`⌘ C Q`, `compare.engines`; **Capture › Visual ›** in
the main menu, **Screenshot › Compare in Chromium, Firefox and WebKit** in the page's context menu)
shoots the active view's page at its breakpoint in Chromium, Firefox and WebKit and diffs every
engine pair pixel by pixel. Each engine shoots the viewport at the breakpoint's size and pixel
ratio with its own user agent - Chromium in a hidden view, Firefox and WebKit in a window of their
own that closes after the shot. Anti-aliased pixels never count, so font smoothing is no
difference; a layout that breaks in one engine is. The status bar says when it starts and how many
engine pairs differ when it is done.

An engine that cannot run - Firefox not installed, WebKit switched off or not downloaded - is left
out and named with its reason; the others are still compared. One comparison runs at a time.

The results go to `.rbrowser/out/engine-compare/<run>/`: each engine's screenshot, a difference
image per pair, `report.json` and `report.html`. The report is the one of the
[environment comparison](sessions-and-environments#the-diff-run) with the engines in place
of the environments: per pair **same**, **differs** or **different size**, the two images side by
side, a slider between them, the difference image and the **Differing areas** (position and size
in pixels).

Under **Settings › Capture › Engine compare**, for the project or locally
([reference](settings#engine-compare)):

| Setting | Default | What it does |
| --- | --- | --- |
| **Colour threshold** (`engineCompare.threshold`) | empty: `visual.threshold` | How different two pixels may be and still count as equal (0 to 1) |
| **Tolerated difference** (`engineCompare.maxDiffPercent`) | 0 | The share of differing pixels, in percent, up to which two engines count as the same - 0.5 ignores a caret or a counter |
| **Settle pause** (`engineCompare.waitMs`) | 1000 | The pause after the page loaded in each engine, in ms; Firefox and WebKit report no quiet network, so this is their wait |

**MCP:** `compare_engines` (`target`, `breakpoint`, `engines`, `url`, `threshold`,
`maxDiffPercent`) answers when done with the folder, the report, each engine's shot and per pair
the status, the share of differing pixels, the difference image and the differing areas. A `url`
is held to the rules of `navigate`: http or https, or a file inside the project.

**Limits today:** the comparison is of pixels; comparing the boxes of elements per selector would
need a script in every engine's view, which rBrowser does not run yet. Capture preparation
(hiding banners, freezing animations) is not applied, since Firefox and WebKit have none.

## Keys

| Keys | Command |
| --- | --- |
| `⌘ V U` | Update engines (download WebKit) |
| `⌘ V K` | Switch WebKit windows on or off |
| `⌘ R F` | Start or stop the Firefox windows |
| `⌘ B E` | Choose the engine of the active view (the engine badge's menu) |
| `⌘ R E` | Restart an external engine |
| `⌘ V D` | Arrange the external windows |
| `⌘ V W` | Bring the external windows to the front |
| `⌘ R S` | Restart the Node sidecar |
| `⌘ C Q` | [Compare the engines at this breakpoint](#compare-the-engines) |

`⌘` is the leader `Ctrl+Shift+Space`. All engine settings are in
[Settings reference › Engines](settings#engines).
