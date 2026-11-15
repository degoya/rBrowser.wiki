# Screenshots

One key captures every breakpoint: each view as a PNG at its emulated size and pixel ratio - a
393 x 852 view at pixel ratio 3 gives a 1179 x 2556 px image - however small it is drawn in the
grid. A view scrolled out of sight is captured too. Only the grid's Chromium views are captured
for now; Firefox and WebKit windows are not.

## What you can capture

| Keys | Command | What it captures |
| --- | --- | --- |
| `⌘ C S` | `capture.views` | The active view, its viewport |
| `⌘ C A` | `capture.all_viewport` | Every view, its viewport |
| `⌘ C F` | `capture.full_page` | Every view, the whole page; the view is back at its breakpoint size afterwards |
| `⌘ C L` | `capture.element` | One element: click it in the view (the cursor picks it), captured with **Element padding** around it |
| `⌘ C O` | `capture.overview` | One **overview image**: every view side by side, with label, size, engine and environment above each |
| `⌘ C D` | `capture.delay_cycle` | Cycle the delay for this session: 0, 5 or 10 s |

A **delay** gives you time to open a hover menu or a dropdown before the capture. A notice
tells you when the screenshot will be taken and where the files went.

The same is in the [page's context menu](grid-and-views#the-pages-context-menu) under
**Screenshot ›**, for the view you right-clicked: **This view** (viewport or full page),
**Element under the cursor** - the element you right-clicked, no picking - **All views**
(viewport or full page) and **Overview**.

## Without cookie banners and animations

A cookie banner covers half of a mobile screenshot, and a carousel that moved on makes two
captures of the same page differ. So before **every** capture - screenshots, the overview image,
[visual regression](visual-regression), [sitemap capture](sitemap-capture) and the
[environment comparison](sessions-and-environments#comparing-environments) - rBrowser
prepares the page:

- **Hides cookie banners, consent dialogs and chat widgets**: those of a built-in list of common
  consent managers (OneTrust, Cookiebot, Usercentrics, Didomi, Borlabs, Klaro, CookieYes,
  Complianz and others) and chat widgets, plus the project's own selectors. A scroll lock the
  banner put on the page is lifted for the capture.
- **Freezes motion**: CSS animations and transitions, the text caret, and videos (paused on their
  first frame), with `prefers-reduced-motion: reduce` during the capture.
- Waits **Settle time** (`capture.settleMs`, 100 ms), then captures.

Afterwards everything is undone: the banner is back, the animation runs on, the view looks as
before. rBrowser never clicks a banner's buttons - it gives no consent and refuses none.

| Keys | Command | What it does |
| --- | --- | --- |
| `⌘ C H` | `capture.toggle_hide_banners` | Hide cookie banners or keep them, for this session |
| `⌘ C N` | `capture.toggle_freeze` | Freeze animations or let them run, for this session |
| `⌘ C P` | `capture.preview_clean` | Show in the active view what a capture hides and freezes; again ends the preview |

To hide an element of your own - a promo bar, a "new version" toast - add its CSS selector to
**More elements to hide** (`capture.hideSelectors`, at most 200) in the project config:

```json
"capture": { "hideSelectors": ["#promo-bar", ".release-toast"] }
```

## Where the files go

By default into `.rbrowser/out/screenshots/` in the project, named by **File name pattern**
(`capture.pathPattern`, `{date}/{breakpoint}`): one folder per run, one file per breakpoint.
Placeholders: `{date}`, `{day}`, `{time}`, `{env}`, `{breakpoint}`, `{view}`, `{mode}`,
`{width}`, `{height}`, `{dpr}`; a `/` starts a folder.

**Screenshot folder** (`capture.dir`) chooses another folder. A project may only name a folder
inside the project; your user settings may name an absolute one. MCP cannot change it.

## From the command line

Against the project's running rBrowser:

```powershell
rbrowser screenshot                              # every view, viewport
rbrowser screenshot --views mobile,desktop --full
rbrowser screenshot --element "#hero" --delay 5
rbrowser screenshot --overview --json --out C:\shots
```

| Option | What it does |
| --- | --- |
| `--views <ids>` | Breakpoint ids or view ids, comma-separated; every view when absent |
| `--full` | The whole page |
| `--element <selector>` | One element by CSS selector, with the element padding |
| `--overview` | One overview image |
| `--delay <s>` | Wait first, at most 60 s |
| `--out <dir>` | Another folder (a WSL path is translated) |
| `--json` | The answer as JSON (paths, sizes, errors) instead of one path per line |

Exit codes: 0 done, 1 a view failed, 3 no running rBrowser for the project.

## For AI agents

The MCP tool `screenshot` takes `target` (`"all"`, a view id or a breakpoint id), `mode`
(`viewport`, `fullPage`, `element` with `selector` or `at: { x, y }` - CSS px of the page from
the viewport's top-left corner, one view - and `padding`), `overview`, `delayMs`,
`save`, and `hideBanners` and `freezeAnimations`, which override the settings for one call
(`visual_compare`, `visual_baseline_update`, `sitemap_capture` and `env_compare` take them
too). With `save: false` it answers the images themselves instead of paths, all views together
at most **Largest answer** (`mcp.maxAnswerBytes`). See [MCP tools](mcp-tools).

## Settings

Under **Settings › Capture › Screenshots** (project, local or user):

| Setting | Default | What it does |
| --- | --- | --- |
| **Screenshot folder** (`capture.dir`) | `.rbrowser/out/screenshots` | Where the files go |
| **File name pattern** (`capture.pathPattern`) | `{date}/{breakpoint}` | The name below the folder |
| **Element padding** (`capture.elementPadding`) | 16 px | Space around an element screenshot |
| **Delay** (`capture.defaultDelay`) | 0 | 0, 5 or 10 s before a capture from a key, the toolbar or the palette |
| **Labels in the overview** (`capture.overviewLabels`) | on | Label, size, engine and environment above each view |

Under **Settings › Capture › Cookie-banner hiding** (project, local or user):

| Setting | Default | What it does |
| --- | --- | --- |
| **Hide cookie banners** (`capture.hideBanners`) | on | Hide banners, consent dialogs and chat widgets before each capture |
| **Use the built-in list** (`capture.useBuiltinList`) | on | Hide the elements of rBrowser's list of consent managers and chat widgets |
| **More elements to hide** (`capture.hideSelectors`) | empty | The project's own CSS selectors, beside the built-in list |
| **Freeze animations** (`capture.freezeAnimations`) | on | Freeze animations, transitions, the caret and videos |
| **Settle time** (`capture.settleMs`) | 100 | Milliseconds to wait after hiding and freezing (0 to 5000) |

## Edit and record

- **Annotate, redact and crop** a screenshot in the [Screenshot editor](screenshot-editor):
  `⌘ C E` opens the newest one. *(Built for 0.8.)*
- **Record a video** of one view (`⌘ C V`) or all views (`⌘ C W`): see
  [Video recording](video). *(Built for 0.8.)*

Comparing screenshots against saved baselines is [Visual regression](visual-regression);
comparing environments pixel by pixel is
[Comparing environments](sessions-and-environments#comparing-environments).
