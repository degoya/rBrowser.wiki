# Responsive images

The **Responsive images** panel shows, live in every view, which image file the browser took from
`srcset` or `<picture>` and whether it fits: too large or too small for the size it is drawn at
times the view's **device pixel ratio**. It needs no Lighthouse run, and each view is measured at
its own pixel ratio - a phone view at 3x needs other files than a desktop view at 1x. It comes
with the first-party plugin `responsive-images`; its findings also go to the Findings panel with
every other check ([Checks and findings](checks)).

## Open it

| Keys | Command | What it does |
| --- | --- | --- |
| `⌘ P V` | `plugin.responsive_images.panel` | Shows the **Responsive images** panel |
| `⌘ K N` | `plugin.responsive_images.check` | Checks the images of every view; the findings go to the Findings panel |
| `⌘ K K` | `checks.run_all` | Runs it with every other check |

`⌘` is the leader `Ctrl+Shift+Space`. The [page's context menu](grid-and-views#the-pages-context-menu)
has the check under **Checks ›** for the view you right-clicked.

## The panel

One tab per view, named with its label and pixel ratio (*Mobile · 3x*), with the page's address,
its size in CSS pixels and the ratio. Each image is a row of a table:

| Column | What it shows |
| --- | --- |
| **Image** | The image, where its file came from (*from srcset*, *from `<source media="...">`*, *from src*) and its flags: **LCP**, **lazy**, **high priority** |
| **Drawn at** | The size the page draws it at, in CSS px |
| **Needed** | That size times the view's pixel ratio: the pixels the view can show |
| **File** | The file's own pixels |
| **File ÷ needed** | How many times the needed pixels the file has |
| **Problems** | The findings of this image, with their severity |

**Only images with problems** hides the rest. Hovering a row marks the image in **every view**,
scrolled into sight. **Check again** reads the views again; **Send to the findings panel** sends
the findings there. An image that cannot be measured says why: *not loaded yet*, *not shown*,
*too small to measure*, or *vector, sharp at any size*.

## What it checks

| Rule | Finding |
| --- | --- |
| `oversized` | The file has more than **Too large above** times the pixels the view needs: the view loads more than it shows |
| `undersized` | The file has fewer than **Too small below** times the pixels the view needs: it looks blurred |
| `sizes-missing` | A `srcset` (on the `<img>` or a `<source>`) gives widths (`w`) but no `sizes`, so the browser takes the full viewport width and picks too large a file |
| `lcp` | The page's Largest Contentful Paint image loads lazily (`loading="lazy"`) or without `fetchpriority="high"` |

Each finding names the view's pixel ratio. When the page names no LCP element, the largest image
of the first screen is taken for it, and the panel says so. A problem Lighthouse also reports for
the same image in the same session - a file too large, too small, a late LCP image - is shown as
**one** finding with both sources. CSS background images and image formats (AVIF, WebP) are left
to [Lighthouse](checks#lighthouse).

## Settings

Under **Checks › Responsive images** ([reference](settings#responsive-images)):

| Setting | Default | What it does |
| --- | --- | --- |
| **Too large above** (`responsive-images.oversizeFactor`) | 1.5 | A file with more than this many times the needed pixels is too large (1.1 to 10). 1.5 flags a 1200 px wide file drawn 300 CSS px wide at 2x |
| **Too small below** (`responsive-images.undersizeFactor`) | 1 | A file with less than this many times the needed pixels is too small (0.1 to 1); one pixel of rounding is allowed |
| **Check the LCP image** (`responsive-images.checkLcp`) | on | Checks that the LCP image loads eagerly and with `fetchpriority="high"` |

The rules' levels are set in [Tune the rules](checks#tune-the-rules).

## For AI agents

`images_check` (`target`) answers the images of the views, each measured at its view's pixel
ratio, with the findings; it is part of `checks_run` too. `images_mark` (`targets`, `clear`)
marks an image by its CSS selector in the views named, or clears every mark. See
[MCP tools](mcp-tools).
