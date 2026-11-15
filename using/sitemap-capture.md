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
3. **Capture.** Each page is loaded in hidden views with the emulation of each breakpoint, waits
   until the network is idle (or for a selector, or a delay), and is captured full page or
   viewport. The visible grid stays usable: the hidden views are not part of it and never
   synced.
4. **Look at the result.** An HTML gallery - pages by breakpoints, filters by breakpoint and
   status, a large view, and the list of failures (404, timeouts, redirects).

A run can be cancelled at any time and **resumed** without capturing a page twice; failed pages
can be retried. Several pages load at once, throttled per host, and `robots.txt` can be respected.

Output: `.rbrowser/out/sitemap-capture/<run>/<page>/<breakpoint>.png` with `run.json` (URLs, status,
duration, errors) and the gallery.

## Cookie banners and animations

Before each page is captured, the hidden view gets the same preparation as every other screenshot:
cookie banners and chat widgets hidden, animations and videos frozen, all undone afterwards - see
[Screenshots without cookie banners and animations](screenshots#without-cookie-banners-and-animations).
The settings are the capture-wide ones under **Settings › Capture › Cookie-banner hiding**
(`capture.*`); `sitemap_capture` takes `hideBanners` and `freezeAnimations` for one run.

The older `sitemap.hideSelectors` is **deprecated**: it is empty by default, and selectors still
listed there join `capture.hideSelectors`. Move them to `capture.hideSelectors`.

## Safety

The capture only follows the site's own pages: a redirect to another origin, and addresses that
point into your private network when the sitemap came from the internet, are skipped and listed.

## Keys and tools

| Keys | Command | MCP |
| --- | --- | --- |
| `⌘ C M` | Capture the sitemap | `sitemap_capture` (starts a run, answers its id) |
| `⌘ C X` | Cancel the capture | `sitemap_cancel` |
| `⌘ P G` | Sitemap capture panel | `sitemap_status` |

From the command line: `rbrowser capture sitemap [<url>] [--breakpoints a,b] [--env staging]
[--max N] [--compare] [--json]`; `--compare` compares every page with its
[visual regression](visual-regression) baselines. The settings are under **Settings ›
Capture › Sitemap**.
