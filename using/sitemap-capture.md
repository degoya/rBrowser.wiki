# Sitemap capture

Screenshots of **every page of your sitemap in every breakpoint**, in the background, while you
keep working in the grid - for a review of a whole site, or to find the one page that breaks at
768 px.

## How it works

1. **Find the pages.** rBrowser reads the site's `robots.txt` for `Sitemap:` lines, else
   `/sitemap.xml` or `/sitemap_index.xml`; sitemap indexes and gzipped sitemaps are followed. You
   can also give a sitemap URL or file, or a plain list of URLs. For an environment behind
   [Basic auth](sessions-and-environments#checks-that-fetch-the-page-themselves) these
   files are read with its stored credentials; without them the capture says the site asks for
   a sign-in.
2. **Choose.** On the [start page](#choose-the-pages-in-a-tree): pages and whole areas of the
   site in a tree, the environment and the views. MCP and the command line choose with include
   and exclude patterns, at most N pages, a sample (one page per URL pattern), by `hreflang`
   language or by `lastmod` date, or with a list of URLs. URLs of the live sitemap can be
   **rewritten to an environment** - capture `local` or `staging` with the live site's page
   list; the path stays.
3. **Capture.** Each page loads in render views of their own - browsers without a window, one per
   breakpoint with its emulation, in the session of the breakpoint - waits until the network is
   idle (or for a selector, or a delay), and is captured full page or viewport. The visible grid
   stays usable: the render views are not part of it, take no input, are never synced and are
   hidden from Playwright and other CDP clients. For a full-page shot the page is first scrolled
   through once, so lazily loaded images load (up to 4 seconds, as for every
   [full-page screenshot](screenshots#long-pages); a shot whose images are still loading then
   is taken anyway, and its PNG records it). Then the page is scrolled one viewport at a time
   and stitched, with the render view at its breakpoint's size, so the shot is the whole page at
   the breakpoint's width, height and pixel ratio, mobile breakpoints and pixel ratios of 2 and 3
   included.
4. **Look at the result.** The [gallery](#the-gallery) - pages by breakpoints, filters by
   breakpoint and status, a large view, and the list of errors (404, timeouts, redirects).

## Choose the pages in a tree

**Capture the sitemap (choose pages and views)** (`⌘ C M`, ≡ › Capture › Sitemap, or **Capture
the sitemap** in the sitemap bar) opens the start page in rBrowser's pages window. It works in
two steps:

1. **Finding the pages.** The page finds the project's sitemap from its start URL, with the
   include and exclude patterns of **Settings › Capture › Sitemap**, and shows the progress;
   **Cancel** stops it, **Find the pages again** starts over. The page says how many pages it
   found and where ("1,204 pages found in https://example.com/sitemap.xml"), and when a limit
   cut the sitemap short.
2. **Choosing them.** The pages stand as a **tree by path**: the site, then a node per folder of
   the path (`/de`, `/de/products`, ...), then the pages, each node with the number of pages
   below it. A page whose path is also a folder of other pages is the folder's first entry; a
   query string never makes a folder.

- **A checkbox per node** chooses its whole subtree; a node with only some pages chosen shows a
  partial state. **All** and **None** choose or clear every page - with a search typed in
  **Search the pages**, only the pages it matches.
- **Environment** moves the chosen pages to another environment's origin, the path kept; **As
  found in the sitemap** captures them where they are.
- **Views**: **All views** or **Visible views only** - the breakpoints the grid shows (see
  [below](#only-the-visible-views)); each choice names how many breakpoints it takes.
- **The counter** says what Start does: "12 pages × 3 views = 36 shots". **Start capture** is
  off until at least one page is chosen.

Start hands the run to the sitemap bar, which shows its progress, and the window closes. A start
that is refused - a capture already running, pages found too long ago or in another project, an
environment no longer in the project, no Chromium breakpoint in the views chosen - stays on the
page with the reason in a sentence, and Start is free again. The page remembers the last choice
of views and environment in the window; no setting holds it.

The tree draws only the rows on screen, so a sitemap of 10,000 pages stays fluid. It is a
keyboard tree with one stop in the tab order: Up and Down move, Right and Left open and close,
Home, End, Page Up and Page Down jump, Space chooses, Enter opens or closes a folder.

rBrowser captures only pages the finding found: the start names its discovery, and a page that
is not in it is refused. A discovery belongs to the project it was made for; the last four are
kept. One capture takes at most 100,000 pages.

## Only the visible views

**Capture sitemap (visible views)** (`⌘ C J`, ≡ › Capture › Sitemap) starts at once, over
the project's sitemap, in the breakpoints the grid shows - those the layout does not hide
(**Hidden** of the layout, or of the preset chosen) and, in a grid with cells, those in a cell.
The list is taken when the capture starts and kept in `run.json`; switching the layout during
the run changes nothing. Firefox and WebKit breakpoints are not captured; with no Chromium
breakpoint visible the start is refused with that reason. The start page's **Visible views
only** is the same choice.

A run can be cancelled at any time and **resumed** without capturing a page twice; failed pages
can be retried. Several pages load at once, throttled per host, and `robots.txt` can be respected.

Output: `.rbrowser/out/sitemap-capture/<run>/<page>/<breakpoint>.png` with `run.json` (URLs, status,
duration, errors) and the gallery. The run folder is named by the local time the run started,
daylight saving time included (UTC with **Time in file names**, `ui.fileNameTime`, Settings ›
General › Language); the times inside `run.json` are UTC.

## While it runs

When a capture starts - from the menu, a shortcut, MCP or the command line - the status bar says
**Sitemap capture started: N pages × M breakpoints, K shots**, and the **sitemap bar** opens over the
toolbar with the progress: shots done of all, failed, and the time left. It stays until you close
it (Escape or **Close**); **Cancel** stops the run, and the toolbar's **Sitemap** indicator opens
the bar again. Starting a capture while one runs opens the bar on the running one.

Each screenshot has its own deadline, **Screenshot timeout** (`sitemap.shotTimeoutSec`, 15 s); the
whole page has **Page timeout** (`sitemap.timeoutSec`). A shot that fails is retried as
**Retries** says; its reason - `screenshot: no frame within 15 s`, `navigate: ...`, `timeout` -
is in the gallery's failure list, in `run.json` and in the log (the page's address without its
query).

A full-page shot of a long page is taken as every [full-page screenshot](screenshots#long-pages):
scrolled one viewport at a time at the breakpoint's height, so `vh` heights are as in the
browser, and stacked into one PNG of at most 65535 px and 256 megapixels; a longer page is cut
there. Fixed and sticky elements appear once, at the top. A render view has no window and paints
only its viewport, so a page it cannot scroll - one whose scripts do not run, for example - fails
its shot with `full_page.not_scrollable` rather than saving its top again for every section.

## The gallery

The sitemap bar has **Open the gallery** from the start of a capture: the gallery opens while the
capture runs as well as after it. So does **Open the sitemap gallery** under ≡ › Capture ›
Sitemap; it and **Cancel the sitemap capture** there act on a capture from the moment it starts,
before its first shot. It opens in **a window of rBrowser's own** - never in the grid's views - or in your browser: **Open the
gallery in** (`sitemap.galleryOpensIn`, `window` or `system`); `sitemap_gallery` always opens
the window. The window shows one gallery at a time; opening another one loads it there. A link in
the gallery opens like every link from rBrowser (`ui.openLinksIn`). **Open the sitemap gallery**
(`⌘ C I`, ≡ › Capture › Sitemap) and the MCP tool `sitemap_gallery` open the latest run's
gallery, or the one of a run you name. `sitemap_gallery` answers the run, where the gallery opened
and the path of the run's `index.html` - `null` until the capture has ended and written it.

### The gallery window

The window shows the gallery as a page of rBrowser, in the app's look and its light or dark
theme:

- **The header** names the site the pages came from, the run, its state (**Running**,
  **Cancelled**, **Finished**) and how many pages in how many breakpoints.
- **Breakpoints** shows one breakpoint's column, **All** every one. **Status** shows only the
  pages without a problem (**OK**) or only those with one (**Problems**); a problem is an HTTP
  status of 400 or more, a redirect or a failed shot.
- **The contact sheet** has a row per page and a column per breakpoint. A shot is as wide as
  **Gallery thumbnail width** (`sitemap-capture.thumbnailWidth`, Settings › Capture › Sitemap):
  160, 240, 320, 480 or 640 px, 320 by default. A run compared with its
  [baselines](visual-regression) shows each shot's status and the share of pixels that
  differ.
- **Click a shot** to see it large. **Previous** and **Next**, or the Left and Right arrow keys,
  step through the shots the filters show; Escape or **Close** goes back.
- **Errors** lists every page with a problem and what it was.

While the capture runs, the window reads the run again every 5 seconds, so the sheet fills as the
shots come in. A run of more than 2000 pages shows its first 2000 and says so; the run's
`index.html` has them all.

### The gallery in your browser

With **Open the gallery in** set to `system`, your browser opens the run's `index.html` - the
gallery to keep or to share, in the run's folder. It shows the same sheet, filters and errors,
follows the system's light or dark setting, and opens a shot large with a click. Its thumbnails
have the width **Gallery thumbnail width** had when the capture wrote the file.

The capture writes `index.html` when it ends, finished or cancelled. Before that, **Open the
gallery** with `system` opens nothing; a notice says the file comes at the end, and its
**Setting** button opens **Open the gallery in**, where **A window of rBrowser** shows the capture
while it runs.

## Cookie banners and animations

Before each page is captured, the render view gets the same preparation as every other screenshot:
cookie banners and chat widgets hidden, animations and videos frozen, all undone afterwards - see
[Screenshots without cookie banners and animations](screenshots#without-cookie-banners-and-animations).
The settings are the capture-wide ones under **Settings › Capture › Cookie-banner hiding**
(`capture.*`); `sitemap_capture` takes `hideBanners` and `freezeAnimations` for one run.

The older `sitemap.hideSelectors` is **deprecated**: it is empty by default, and selectors still
listed there join `capture.hideSelectors`. Move them to `capture.hideSelectors`.

## Safety

The capture only follows the site's own pages: a redirect to another origin, and addresses that
point into your private network when the sitemap came from the internet, are skipped and listed.
The gallery window shows the shots of the run it shows and no other file of the disk; the
`index.html` runs no script.

## Keys and tools

| Keys | Command | MCP |
| --- | --- | --- |
| `⌘ C M` | Capture the sitemap: the [start page](#choose-the-pages-in-a-tree) | `sitemap_discover` (finds the pages, captures nothing), `sitemap_capture` (starts a run, answers its id) |
| `⌘ C J` | Capture sitemap (visible views) | `sitemap_capture` with `views: "visible"` |
| `⌘ C X` | Cancel the capture | `sitemap_cancel` |
| `⌘ C I` | Open the sitemap gallery | `sitemap_gallery` |
| `⌘ P G` | Sitemap capture panel | `sitemap_status` |

`sitemap_discover` answers a `discoveryId`, every page found in the tree's order and the tree
(each node with its name, `first` and `count`: its pages are `pages[first..first+count]`, down to
`depth` levels, 3 by default). `sitemap_capture` with that `discovery` and `urls` captures
exactly those pages; a URL the discovery did not find is refused. `views: "visible"` takes the
breakpoints the grid shows; it and `breakpoints` exclude each other.

From the command line: `rbrowser capture sitemap [<url>] [--breakpoints a,b | --visible]
[--env staging] [--max N] [--compare] [--json]`; `--compare` compares every page with its
[visual regression](visual-regression) baselines.

- `--list` only finds the pages and prints their URLs, one a line (`--json`: the whole
  discovery with its tree); nothing is captured. The running rBrowser writes the discovery to
  `.rbrowser/out/sitemap-discover/<id>.json`. It takes no `--visible`, `--breakpoints`, `--env`,
  `--compare`, `--session`, `--urls` or `--resume`.
- `--urls <file>` captures exactly the URLs of a `.txt` file inside the project - one a line,
  `#` starts a comment, at most 100,000 - each one a page the sitemap names; the running rBrowser
  reads the file.

The settings are under **Settings › Capture › Sitemap**.
