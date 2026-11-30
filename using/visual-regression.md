# Visual regression

Save how every breakpoint of a page looks as a **baseline**, change your CSS, and compare: rBrowser
captures every view again, compares it pixel by pixel with its baseline and shows exactly which
breakpoints changed, with a diff image.

## Save baselines and compare

| Keys | Command | What it does |
| --- | --- | --- |
| `⌘ C B` | `visual.baseline_update` | Save every view of the current page as its baseline |
| `⌘ C R` | `visual.compare` | Compare every view with its baseline |
| `⌘ C C` | `visual.compare_visible` | Compare the views the grid shows with their baselines |
| `⌘ C G` | `visual.lfs_setup` | Set up Git LFS for the baselines (below) |

The Findings panel has a **Visual regression** row with **Compare** and **Update baselines** and
its own **Run in**: **All views**, **Visible views** (the breakpoints the grid shows when the run
starts) or **Chosen breakpoints** - the same choice as for the
[checks](checks#run-the-checks), remembered on its own. Only the views of that choice are
captured; the baselines of every other breakpoint stay as they are. A chosen breakpoint no view
shows is named in a notice rather than skipped silently.

A comparison ends with a notice - "2 of 6 view(s) differ from their baselines" - and the folder
of the diff images (below the screenshot folder, `visual/<run>/<page>/<breakpoint>-diff.png`).
Each view's result is also a finding of the plugin `visual-regression` in the Findings panel:

| Rule | Severity | Means |
| --- | --- | --- |
| `differs` | error | The view differs from its baseline |
| `size-mismatch` | error | Capture and baseline have different sizes (the page got longer, say) |
| `no-baseline` | info | No baseline yet for this view |
| `unreliable` | warning | The baseline was taken with another monitor DPI, engine version, viewport or full-page setting |
| `failed` | warning | The view could not be captured or compared |

A view whose baseline was taken on a different setup is compared all the same, but reported as
**unreliable**: font smoothing and display scaling change pixels a person does not see. **Fail on
a different setup** (`visual.failOnMetaMismatch`) makes that an error.

### Baselines without cookie banners and animations

Saving a baseline and comparing both capture the views with the same preparation as every
screenshot: cookie banners and chat widgets hidden, animations, transitions, the caret and videos
frozen - so a carousel that moved on is no longer a difference
([Screenshots](screenshots#without-cookie-banners-and-animations)). Keep the settings
(`capture.hideBanners`, `capture.freezeAnimations`, `capture.hideSelectors`) the same for saving
and comparing. A baseline saved **before** this preparation existed, or with it switched off, may
still show a banner or another animation frame: save it again with `⌘ C B`.

AI agents use `visual_baseline_update` and `visual_compare`; both take `target` - `"all"`,
`"visible"`, a view id, a breakpoint id or a list of view ids and breakpoint ids - and
`hideBanners` and `freezeAnimations` to override the settings for one call. The answer names
the breakpoints no view shows (`notShown`). Setting up Git LFS is left to you.

## Where baselines live

In the project, so the team shares them: `.rbrowser/baselines/<page>/<breakpoint>.png`, with a
`meta.json` per page that records how each was taken: viewport, pixel ratio, monitor DPI, engine
and its version, rBrowser's version, full page or not, the page's address (without query and
fragment), the date, and the machine's name and operating system. Machine and operating system
are only recorded, never compared - a team shares its baselines across machines.

**Baseline folder name** (`visual.slugStrategy`) decides how a page's address names its folder: the path only (`path`,
default - local and staging share their baselines), host and path, or path and query.

## Git LFS

Baseline images are large and change often; they belong in **Git LFS**, not in the Git history.
After saving baselines, rBrowser checks that LFS stores `.rbrowser/baselines` and is installed
(**Check Git LFS**, `visual.lfsCheck`, on), and says so when it is not.

**Set up Git LFS for the baselines** (`⌘ C G`) then does it for you, and only when you run it:

1. adds this line to `.gitattributes` (only PNGs under the baselines folder):

   ```text
   .rbrowser/baselines/**/*.png filter=lfs diff=lfs merge=lfs -text
   ```

2. runs `git lfs install --local` for this repository.

Commit `.gitattributes` with the baselines. `git lfs` itself must be installed on your machine
([git-lfs.com](https://git-lfs.com)). rBrowser never changes your Git configuration otherwise, and
an AI agent cannot run this command.

## Settings

Under **Settings › Capture › Visual regression** (project or local):

| Setting | Default | What it does |
| --- | --- | --- |
| **Colour tolerance** (`visual.threshold`) | 0.1 | How different two pixels may be and still count as equal (0 to 1); anti-aliased edges are tolerated apart from it |
| **Full page** (`visual.fullPage`) | on | Compare the whole page, not only the viewport |
| **Baseline folder name** (`visual.slugStrategy`) | `path` | See above |
| **Check Git LFS** (`visual.lfsCheck`) | on | See above |
| **Fail on a different setup** (`visual.failOnMetaMismatch`) | off | See above |

## Limits

- Only the grid's Chromium views are compared for now (like [screenshots](screenshots)).
- A full-page baseline of a long page is one stitched image of at most 65535 px and 256
  megapixels ([long pages](screenshots#long-pages)).
- Compare baselines only with baselines from the same kind of machine; a CI runner keeps its own.
