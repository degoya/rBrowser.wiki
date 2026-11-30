# rBrowser

![rBrowser](images/rBrowser-logo.png)

rBrowser is a browser for building responsive websites. It shows **every breakpoint of your
project at once**, side by side in one window, and keeps them in step: navigate, scroll, click,
type or hover in one view and every other view does the same. It is written in Rust on Chromium
and runs on Windows and Linux, with test builds for macOS.

## Start here

| If you want to | Read |
| --- | --- |
| Install it | [Installation](installation) |
| Work on a project inside WSL, or drive rBrowser from WSL | [WSL setup](wsl-setup) |
| Start from the command line | [Command line](cli) |
| Get the first breakpoints from your site's CSS | [Breakpoint analyser](breakpoint-analyzer) |
| Set up breakpoints, layout and environments for a project | [Configuration](configuration), [Layouts](layouts), [Environments](sessions-and-environments) |
| Emulate devices, colour schemes, languages and slow networks | [Emulation and devices](emulation) |
| Set a view to another breakpoint or size | [Grid and views](grid-and-views#change-the-size-of-a-view) |
| See one view at its real size in a window of its own | [Pop a view out](grid-and-views#pop-a-view-out-at-its-real-size) |
| Use Firefox and WebKit, download WebKit, use your own Node | [Engines](engines) |
| Load Chrome extensions into the views | [Chrome extensions](extensions) |
| Understand how sync works | [Sync](sync), [Page API and message bus](page-api) |
| Follow the grid on a real phone or tablet | [Portal](portal) |
| Reload on save, also inside WSL | [Hot reload](hot-reload) |
| Log in as two users side by side | [Sessions](sessions-and-environments#sessions) |
| Take screenshots of every breakpoint, compare them with baselines | [Screenshots](screenshots), [Visual regression](visual-regression) |
| Collect screenshots, errors and state of all views for a ticket | [Bug report](screenshots#bug-report) |
| Annotate and redact a screenshot, record a video of the views | [Screenshot editor](screenshot-editor), [Video recording](video) |
| Compare local, staging and live side by side or pixel by pixel | [Comparing environments](sessions-and-environments#comparing-environments) |
| Put the views in one row, in two parts or freely on a canvas | [Layout modes](layouts#layout-modes) |
| Record a test, run Playwright scripts in every view | [Recorder](recorder), [Flows](playwright-flows), [Playwright](playwright) |
| See what the checks found; check accessibility, SEO and Lighthouse | [Checks and findings](checks), [SEO check](seo) |
| Find unused CSS and JS per breakpoint, check a PWA, collect every view's errors | [Coverage](checks#coverage), [PWA check](checks#pwa-check), [Error report](checks#error-report) |
| Validate the HTML source, inspect and check the page's schema.org data | [HTML validation](checks#html-validation), [Structured data](structured-data) |
| Check images per pixel density, security headers per environment, what loads before consent | [Responsive images](responsive-images), [Security headers](security-headers), [Consent check](consent-check) |
| Find layout breaks between the breakpoints, see container queries | [Width sweep](checks#width-sweep), [Container queries](container-queries) |
| Test right to left and longer translations before translating | [Text direction and pseudo-localisation](emulation#text-direction-and-pseudo-localisation) |
| Open another page in one decoupled view | [A view on its own page](sync#a-view-on-its-own-page) |
| See the console, storage and structure of all views at once; run snippets | [Console, storage, outline, snippets](devtools-panels) |
| Compare requests across views, mock or block them, export HAR | [Network panel and mocks](network-panel) |
| Find overflow and layout bugs, check the tab order; rulers, guides and columns | [Overlays, rulers and guides](overlays) |
| See the page as people with a colour or vision impairment see it | [Simulators](simulators) |
| Lay the design over the page in every breakpoint | [Image overlay](image-overlay) |
| Pick a rendered colour, check contrast, measure line length | [Colour picker and text measure](color-picker) |
| Fill forms with valid or invalid test data | [Form autofill](form-autofill) |
| See which fonts load and render, check them | [Fonts](fonts) |
| Keep the project's `.todo` files (Todo+ format) as checklists | [Todo lists](todo) |
| Inspect an element on Alt+hover, see Web Vitals, read JSON | [Peek, Web Vitals, JSON viewer](inspecting) |
| Find any command by typing | [Command palette](command-palette) |
| Inspect a view | [DevTools](devtools) |
| Change a setting or a key | [Settings window](settings-window) |
| Understand why a project opens restricted | [Workspace trust](workspace-trust) |
| Look up a key | [Keyboard shortcuts](shortcuts) |
| Look up a setting | [Settings](settings) |
| Report a bug | [FAQ: reporting a bug](faq#reporting-a-bug), [About and licences](about) |
| Let an AI assistant drive it | [Set up MCP](mcp-setup), [MCP server](mcp) |
| Add features with plugins | [Plugins](plugins), [Plugin development](plugin-development) |
| Solve a problem | [FAQ and troubleshooting](faq) |

## What it does

- **All breakpoints at once.** A grid of views, each with its own width, height, pixel ratio,
  touch, user agent, colour scheme and other media features; zoom to fit, layout presets, a focus
  mode, environments, DevTools docked or in a window; a key or a click sets a view to another
  breakpoint or size.
- **Configured in the project.** `.rbrowser/config.json` lives in your repository, so the whole
  team opens the same grid. The breakpoint analyser reads your site's CSS (and Tailwind, Bootstrap
  or SCSS files) and writes the first config for you. A project from someone else opens
  restricted until you trust it.
- **Everything in sync.** Clicks, typing, keys, hover and scrolling are replayed as real input in
  every view; a form is submitted once; a view that cannot follow shows a "desynced" badge.
- **Reload on save**, with a CSS-only reload that keeps your page's state, also for projects
  inside WSL.
- **Made for AI agents.** A built-in MCP server where every tool works on all views at once or on
  one: `navigate` once, read the result in every breakpoint.
- **Three engines.** Chromium in the grid, your installed Firefox and a WebKit build as
  synchronised windows.
- **Playwright.** Connect over CDP, run flows in every view at once, record interaction and export
  a Playwright test with one project per breakpoint.
- **Capture.** Screenshots of one view or all, an overview image, visual regression against
  baselines; screenshots of every page of a sitemap in every breakpoint
  *(being built, 0.5)*.
- **Debug and check.** A shared console, storage and network panels with mocks and HAR, an
  outline, snippets, an overflow detector and many more overlays, rulers and guides, an inspector
  on Alt+hover, Web Vitals, a JSON/XML viewer, and accessibility, Lighthouse and SEO checks with
  hreflang; the tab order across views, vision simulators, a design
  image overlay, a colour picker with contrast and line length, form autofill and a fonts panel
  and check *(built, 0.7)*; CSS/JS coverage per breakpoint, a PWA check and an error report per
  view *(built, 0.8)*.
- **More ways to compare.** Horizontal, split and canvas layouts; environments side by side or
  as a pixel-diff report; a screenshot editor with real redaction and video recording of the views
  *(built, 0.8)*.
- **Keyboard first.** Every function has a shortcut through the leader key `Ctrl+Shift+Space`,
  and no shortcut takes a key away from the page you test.

## What it will not do

- No telemetry: logs stay on your machine.
- No Safari: the WebKit engine is Playwright's WebKit build, labelled as such.

## Status

The plan by version is `ROADMAP.md` in the repository; what each release changed is in
`CHANGELOG.md`.

## Privacy, imprint and trademarks

rBrowser sends no telemetry. [Network connections](network-connections) lists every
connection it makes with the setting that switches it off; [Data protection notes](data-protection)
says what it keeps on your computer and how to delete it.

Published by DEGOYA.digital: [Imprint](https://degoya.digital/impressum) ·
[Privacy policy](https://degoya.digital/datenschutz).

Google, Chrome and Android are trademarks of Google LLC. Firefox is a trademark of the Mozilla
Foundation. Apple, Safari, macOS and iPhone are trademarks of Apple Inc. Microsoft and Windows are
trademarks of the Microsoft group of companies. Cloudflare is a trademark of Cloudflare, Inc. All
other product names are trademarks of their owners. They are named here only to say what
rBrowser works with; rBrowser is an independent project, not affiliated with or endorsed by any
of them.
