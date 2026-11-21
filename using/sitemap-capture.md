# Sitemap capture

Screenshots of **every page of your sitemap in every breakpoint**, in the background, while you
keep working in the grid - for a review of a whole site, or to find the one page that breaks at
768 px.

## How it works

1. **Find the pages.** rBrowser reads the site's `robots.txt` for `Sitemap:` lines, else
   `/sitemap.xml` or `/sitemap_index.xml`; sitemap indexes and gzipped sitemaps are followed. You
   can also give a sitemap URL or file, or a plain list of URLs.
2. **Choose.** Include and exclude patterns, at most N pages, a sample (one page per URL pattern),
   by `hreflang` language or by `lastmod` date. URLs of the live sitemap can be **rewritten to an
   environment** - capture `local` or `staging` with the live site's page list; the path stays.
3. **Capture.** Each page loads in render views of their own - browsers without a window, one per
   breakpoint with its emulation, in the session of the breakpoint - waits until the network is
   idle (or for a selector, or a delay), and is captured full page or viewport. The visible grid
   stays usable: the render views are not part of it, take no input, are never synced and are
   hidden from Playwright and other CDP clients. For a full-page shot the render view is made as
   tall as the page and then gets its breakpoint's size back, so the shot is the whole page at
   the breakpoint's width and pixel ratio, mobile breakpoints and pixel ratios of 2 and 3
   included.
4. **Look at the result.** The [gallery](#the-gallery) - pages by breakpoints, filters by
   breakpoint and status, a large view, and the list of errors (404, timeouts, redirects).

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

A full-page shot has limits:

- **At most 16384 device pixels tall** - 16384 CSS px at a pixel ratio of 1, 8192 at 2; a taller
  page is cut there.
- **At most 64 megapixels** - width × height × pixel ratio², a ratio below 1 counted as 1. A page
  beyond that fails its shot with that reason.
- **A frame at the page's height** - when the render view paints none (asked twice, 2 seconds
  each), the shot fails with that reason rather than saving a picture of the wrong size.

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
| `⌘ C M` | Capture the sitemap | `sitemap_capture` (starts a run, answers its id) |
| `⌘ C X` | Cancel the capture | `sitemap_cancel` |
| `⌘ C I` | Open the sitemap gallery | `sitemap_gallery` |
| `⌘ P G` | Sitemap capture panel | `sitemap_status` |

From the command line: `rbrowser capture sitemap [<url>] [--breakpoints a,b] [--env staging]
[--max N] [--compare] [--json]`; `--compare` compares every page with its
[visual regression](visual-regression) baselines. The settings are under **Settings ›
Capture › Sitemap**.
