# Breakpoint analyser

Picking the right breakpoints for a new project by hand is tedious. The **breakpoint analyser**
reads the media queries your site really uses and proposes breakpoints and a grid for
`.rbrowser/config.json`. Nothing is written until you choose.

The analyser is rBrowser's first first-party plugin, `breakpoint-analyzer`. It ships with
rBrowser, bundled and signed with rBrowser's release key, and needs no permission of its own:
it only reads the stylesheets the app hands it, and only the app writes the config.

## What it reads

The analyser loads your pages and reads **every stylesheet** they end up with, cross-origin ones
included, and finds the width boundaries of their `@media` rules:

- `min-width` and `max-width`;
- the range syntax, such as `(width >= 768px)` or `(400px <= width < 800px)`;
- `px`, `em` and `rem` (converted with the page's root font size);
- nested rules and conditions combined with `and`, `,` or `or`.

`@container` queries are counted as a hint only; they never become breakpoints.

Boundaries closer together than `analyzer.mergeTolerancePx` (8 px by default) count as one, so
767, 768 and 770 become a single breakpoint. When the site uses **Tailwind** or **Bootstrap**,
the views are labelled after the framework (`sm`, `md`, ...), otherwise after their width. The
height follows the width: portrait for phones and tablets, landscape from 1024 px on.

## Which pages

The analysis covers the project's `startUrl` and the further pages in `analyzer.urls` - useful
when a page type has its own stylesheet. Up to ten pages count; only `http` and `https`
addresses are read in the app.

## Modes

`analyzer.mode` decides how the boundaries become views:

| Mode | Proposes |
| --- | --- |
| `all` (default) | One view per breakpoint, sorted by width, plus a mobile view below the smallest and a desktop view above the largest |
| `simplified` | Five groups - mobile, large mobile, tablet, laptop, desktop - with one view per group at the group's average width |
| `edges` | Both sides of every boundary: a view on it and one a pixel beside it |

With `analyzer.edgeViews` switched on, mode `all` adds a view one pixel below each boundary.

## The wizard

Open it from the **Checks** button's menu (**Analyse breakpoints**), ≡ › Layout › Breakpoints, the
page's context menu (**Layout ›**) or `⌘ B A` (`breakpoints.analyze`).
`⌘` is the leader `Ctrl+Shift+Space`. The wizard opens in the settings window.

1. Choose a **Mode** (or keep *As in the settings*), add **Further pages** (one URL per line)
   if you like, and click **Analyse**. **Mode** is a drop-down list: Space or Enter opens it, the
   arrow keys choose, Enter takes the choice.
2. The wizard shows how many boundaries it found in how many stylesheets; **Stylesheets and
   boundaries** folds open to list each stylesheet with its number of media queries.
3. **Proposed views** lists the views, each with a check box. When the project already has
   breakpoints, only the **new** ones are listed; *No new breakpoints* means the config has every
   one the site uses. They are added to the existing ones unless you tick **Replace the
   configured breakpoints instead of adding to them**.
4. **The grid** previews the grid the chosen views make, as it will be written: every view at
   one common scale (so a phone is visibly smaller than a desktop), in the grid's arrangement -
   up to four columns, then the next row - with its label centred under it and its size below.
   When the views are added to an existing grid, the preview is titled **The new row below the
   grid** and shows them as that one new row. The picture shrinks with the window; it never
   changes the arrangement.
5. **Write N breakpoints** writes them into `config.json`. Until you click it, nothing is
   written.

**Without a project.** The analysis also runs when no project is open - it only reads the pages,
so it tells you which breakpoints a site uses. Writing needs a project, because the breakpoints
go into its `.rbrowser/config.json`: the wizard says *No project is open* at the top, offers your
**recent projects** to open (the same as `project.open_recent`, `⌘ , P`), and **Write N
breakpoints** stays switched off with the reason beside it. Without recent projects, start
rBrowser in a project folder or set one up with `rbrowser init`.

Only `breakpoints` and `layout` of `config.json` change; every other key stays as it was, and
nothing from `config.local.json` is copied into it.

**Add the detected CSS breakpoints** - `⌘ B N` (`breakpoints.append_detected`) - skips the
wizard: it adds every new breakpoint of the last analysis to `config.json` (and analyses first
when there is none).

## Check when opening

With `analyzer.checkOnOpen` on, rBrowser analyses the site when the project opens. If it finds
breakpoints the config does not have yet, a notice says how many; open the wizard to add them.
Nothing is written by itself.

## Settings

All under **Settings › Breakpoints & Devices › Breakpoint analyser**, stored in the project
(`config.json` or `config.local.json`):

| Key | What it does | Default |
| --- | --- | --- |
| `analyzer.mode` | `all`, `simplified` or `edges` | `all` |
| `analyzer.urls` | Pages to analyse besides the start URL | `[]` |
| `analyzer.edgeViews` | Also a view 1 px below each boundary | off |
| `analyzer.mergeTolerancePx` | Boundaries closer than this count as one | `8` |
| `analyzer.static` | Also read Tailwind, UnoCSS, Bootstrap, SCSS and Less source files (below) | on |
| `analyzer.staticGlobs` | Which project files are read for that | `**/tailwind.config.{js,cjs,mjs,ts}`, `**/{uno,unocss}.config.{js,cjs,mjs,ts}`, `**/*.{css,scss,less}` |
| `analyzer.checkOnOpen` | Look for new breakpoints when the project opens | off |

## `rbrowser init`

`rbrowser init [--url <URL>] [--yes]` writes a first `.rbrowser/config.json` with the analyser's
proposal, before any window exists (see [Command line](cli)). It shows the config
and asks before writing; `--yes` writes without asking. It never writes over an existing config.
Without a proposal it writes a mobile and a desktop view.

`init` fetches the page and its stylesheets directly, without a browser. CSS that a script adds
at run time is therefore **missed**; the wizard in the app loads the page in a hidden Chromium
view and sees that CSS too. If `init` finds too little, run the wizard once the project is open.

`rbrowser init --url file:///C:/site/index.html` analyses a static site on disk. A `file:`
address counts only when you name it on the command line - never from the checked-in config and
never in the app.

## MCP

The plugin brings two MCP tools (see [MCP server](mcp)):

- `breakpoints_detect` - the proposal as JSON; writes nothing.
- `breakpoints_apply` - writes the chosen views of the last proposal into `config.json`.

## Source files

The running site shows only the media queries the current pages use. With **Scan project files**
(`analyzer.static`, on) the analyser also reads the breakpoints your project **defines**, from its
source files - the files that match **Project files to scan** (`analyzer.staticGlobs`):

| Framework | Read from | Labels |
| --- | --- | --- |
| Tailwind v3 | `theme.screens` and `theme.extend.screens` in `tailwind.config.{js,cjs,mjs,ts}` | `sm`, `md`, `lg`, `xl`, `2xl` |
| Tailwind v4 | `@theme { --breakpoint-*: ... }` in a CSS entry that imports `tailwindcss` | `sm` ... `2xl` |
| UnoCSS | `theme.breakpoints` (`presetUno`, `presetWind3`, `presetMini`) or `theme.breakpoint` (`presetWind4`) in `uno.config.{js,cjs,mjs,ts}` or `unocss.config.{js,cjs,mjs,ts}` | the names as written (`2xl`, `3xl`, your own) |
| Bootstrap | `$grid-breakpoints` in the SCSS, or its defaults when Bootstrap is only imported | `sm`, `md`, `lg`, `xl`, `xxl` |
| SCSS, Less | `$breakpoint-*`, `$bp-*`, `$screen-*` (SCSS) and `@breakpoint-*`, `@bp-*`, `@screen-*` (Less) variables - a weaker, heuristic source | their names |

UnoCSS replaces its preset's breakpoints with the config's object instead of merging the two, so
that object is all rBrowser reads; a config without one declares nothing (the preset's defaults
are Tailwind's widths, which the media queries already name). A project that sets its own
**Project files to scan** reads a UnoCSS config only when its list matches the file.

Both sources are merged into one proposal; the wizard shows for each breakpoint where it came
from, and a **hint** for what could not be read statically (a function call, a variable, a raw
query) - never an error. The files are only read, never run: a `tailwind.config.js` is read as
literals, not executed. `node_modules` and dot folders are never
read, and a project inside WSL is read over its `\\wsl.localhost` path. `analyzer.static: false`
gives the run-time proposal alone.
