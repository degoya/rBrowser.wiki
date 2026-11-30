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
| `⌘ C L` | `capture.element` | One element: click it in the view (the cursor picks it), captured with **Element padding** around it. rBrowser's own overlays - rulers, guides, every plugin layer - are passed over: a click on one picks nothing, the next click on the page does |
| `⌘ C O` | `capture.overview` | One **overview image**: every view side by side, with label, size, engine and environment above each |
| `⌘ C D` | `capture.delay_cycle` | Cycle the delay for this session: 0, 5 or 10 s |

A **delay** gives you time to open a hover menu or a dropdown before the capture. A notice
tells you when the screenshot will be taken and where the files went.

The same is in the [page's context menu](grid-and-views#the-pages-context-menu) under
**Capture › Screenshot ›**, for the view you right-clicked: **This view** (viewport or full page),
**Element under the cursor** - the element you right-clicked, no picking - **All views**
(viewport or full page) and **Overview**.

## Long pages

A full-page screenshot is the whole page as it looks in the browser at the breakpoint's size:
at the view's width, its real pixel ratio and its own height. A breakpoint without its own pixel
ratio renders at the screen's - 1.5 at 150 % display scaling - and the image has that many
pixels: a 1920 px wide view gives a 2880 px wide image there.

**Scrolled and stitched.** The viewport keeps the breakpoint's height, so every `vh` height - a
`100vh` hero, a `50vh` panel, `svh`, `lvh` and `dvh` alike - is as tall as in the browser.
rBrowser measures the page at that height, scrolls it **one viewport at a time**, takes each
section while it is in view and stacks the sections into **one PNG**, with no part repeated or
missing; the last section holds only the rows that are left. **Fixed and sticky elements** - a
header, a cookie bar, a chat button - appear **once, at the top**: from the second section on,
rBrowser hides what is fixed or stuck at that moment, and afterwards puts every element back as
it was, also when the capture fails or is cancelled. A page that rBrowser's scripts cannot
scroll is taken beyond the viewport instead, still at the breakpoint's height; in
[sitemap capture](sitemap-capture), whose views have no window, such a page fails its shot
with `full_page.not_scrollable` instead of showing its top again and again.

The image has limits: **at most 65535 px tall and 256 megapixels**. A longer page is cut there;
the screenshot ends at that height, a warning names the view and the height ("mobile: the page
is longer than one image may hold - the screenshot ends after 65535 px."), MCP's answer says
`truncated: true` with the page's whole height, and the PNG records the cut. The **overview
image** shows the top 16384 rows of each view's full page and marks a longer one the same way.

**Lazily loaded images.** Before a full-page screenshot rBrowser scrolls the page through once,
one viewport at a time down to its end, so images with `loading="lazy"` and the images a script
loads when they come into sight (an `IntersectionObserver`) load like they would for a reader.
The view goes back to where you had scrolled it, and the other views do not follow the
scrolling: sync leaves them alone.

**The page settles first.** After the way back rBrowser lets the page settle before it takes
the shot: it waits until the page is quiet, puts finite animations - a reveal on scroll, a
fade-in - at their final look, and waits for the images, the source a `<picture>` or `srcset`
chose and CSS background images. The images and the settling get up to **4 seconds** in all;
then the page is measured, once, for its sections. An image still loading after the 4 seconds
does not stop the screenshot; it is taken as the page is, and MCP's answer says
`imagesPending: true`, and the PNG records it. A viewport or element screenshot is taken as the page stands, without
scrolling.

The same holds for every way to a full page: the menus, `⌘ C F`, `rbrowser screenshot --full`,
MCP `screenshot` with `fullPage`, [sitemap capture](sitemap-capture) and
[visual regression](visual-regression).

**No scrollbars.** No screenshot shows a scrollbar - viewport, full page, element,
[sitemap capture](sitemap-capture) or MCP - whether the view is a desktop view with classic
scrollbars or a mobile one ([Emulation](emulation#scrollbars)).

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
`{width}`, `{height}`, `{dpr}`; a `/` starts a folder. `{date}`, `{day}` and `{time}` are the
local time of the run, daylight saving time included; **Time in file names**
(`ui.fileNameTime`, Settings › General › Language) switches them to UTC.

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
at most **Largest answer** (`mcp.maxAnswerBytes`). Every full-page answer names the page's height
at the breakpoint's height, `pageHeight` (CSS px), marks a cut page with `truncated: true` and
images still loading after the deadline with `imagesPending: true` (see
[Long pages](#long-pages)). See [MCP tools](mcp-tools).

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

## Bug report

One command collects what a ticket needs: `⌘ C U` (`report.create`), **Capture › Bug report** in
the main menu and in the [page's context menu](grid-and-views#the-pages-context-menu), or
the palette. It writes a folder `.rbrowser/out/reports/<time>/` - or `<time>/` in the
**Report folder** you chose, see below - (the time as **File name time**, `ui.fileNameTime`, sets
it) with:

- a screenshot of each view, password fields blacked out, and the overview image of all views;
- the console errors and warnings and the failed requests (status 400 and above, aborted),
  deduplicated over the views;
- the page, the environment, each view's breakpoint and size, emulation and engine, and the
  version of rBrowser;
- `report.md`, all of it as Markdown with the images linked by relative paths, ready to paste
  into a ticket, and `report.zip` with every file of the folder.

Every text runs through the same masking as rBrowser's diagnostics and log: the values of
secret-named query and fragment parameters (tokens and keys, `jwt`, passwords, session ids, OAuth,
CAS and SAML parameters such as `code`, `ticket` and `SAMLResponse`, signed-URL parameters such as
`X-Amz-Signature` and `X-Goog-Credential`), token-shaped path segments (UUIDs, long runs of
letters and digits), credentials in an address, `Authorization`, cookie and `Set-Cookie` values;
request headers and bodies are never read. On the screenshots, password fields are blacked out -
also one a "show password" button turned into a text field, and fields whose name, id,
autocomplete, label or placeholder says password, secret, token or PIN. Nothing leaves your
machine. A Firefox or WebKit view is listed with the reason it has no screenshot.

**Preview before saving.** With **Preview before saving** on (the default), the finished,
masked report opens the **Bug report preview** window first: how many screenshots were taken and
`report.md` exactly as it will be written, as plain text. **Save** writes the report;
**Cancel** - or closing the window, a newer report or ten minutes without an answer - drops it
with its screenshots, and nothing is saved. A report an MCP client asks for waits for your
**Save** too.

The status bar names the folder with an **Open folder** button and a **Copy Markdown** button,
which copies the report's masked `report.md` to the clipboard ("Markdown copied") - to paste
into a ticket. `⌘ C Y` (`report.open_folder`) opens the last report's folder at any time.

Under **Settings › Capture › Bug report** (project or local):

| Setting | Default | What it does |
| --- | --- | --- |
| **Report parts** (`report.include`) | all | Screenshot of each view, overview image, console errors and warnings, failed requests, page and environment, breakpoint and emulation, rBrowser version and engines |
| **Open the editor after a report** (`report.annotate`) | off | Opens the [Screenshot editor](screenshot-editor) on the report's newest image once the report is saved; the edited copy is saved beside the editor's other images, the report keeps the original |

Two more, your own only (user settings, protected - neither MCP nor the project config can set
them):

| Setting | Default | What it does |
| --- | --- | --- |
| **Report folder** (`report.folder`) | empty: `.rbrowser/out/reports/` | An existing absolute folder, chosen with the folder dialog, for the reports - outside the project to keep them out of the repository; each report gets a folder of its own in it |
| **Preview before saving** (`report.preview`) | on | Shows the masked text before the report is saved |

**Limits today:** a screenshot cannot be annotated before the report is saved - the editor opens
afterwards, and its edited copy is not in the report's ZIP. **Copy Markdown** is a button only,
with no command or key: only a click may write the clipboard.
AI agents call the MCP tool `bug_report { target, note? }` (`target` `"all"` by default; `note`,
what went wrong, at most 2000 characters, masked and written into `report.md`). It answers with
the paths of the folder, `report.md` and `report.zip`, never their content.

## Edit and record

- **Annotate, redact and crop** a screenshot in the [Screenshot editor](screenshot-editor):
  `⌘ C E` opens the newest one. *(Built for 0.8.)*
- **Record a video** of one view (`⌘ C V`) or all views (`⌘ C W`): see
  [Video recording](video). *(Built for 0.8.)*

Comparing screenshots against saved baselines is [Visual regression](visual-regression);
comparing environments pixel by pixel is
[Comparing environments](sessions-and-environments#comparing-environments).
