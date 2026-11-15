# Fonts

Every font of every view in one panel: where it comes from, how large its files are, where it is
used, what Chromium **really rendered**, and how the text sizes change across the breakpoints -
plus a check for privacy, performance and readability.

| Keys | Command |
| --- | --- |
| `Ctrl+Shift+Space P Y` | Show the Fonts panel |
| `Ctrl+Shift+Space K F` | Check the fonts of every view |

## The panel

The panel is built with Nuxt UI, light or dark with the app's theme. A **status line** at the top
sums up what the views hold ("2 views, 3 families; no fonts from mobile"), what the last action
said, or that the panel waits for the plugin. Two tabs divide the rest: **Fonts** and **Sizes per breakpoint**.

- **Fonts:** one line per family with a **preview** - a sample line set in the font itself - and
  badges for its **source** (Google Fonts, Adobe Fonts, your own server, another host, inline,
  installed), its file size, the elements set in it, its findings and the views. Open a family
  for its detail, in sections that remember whether you left them open or closed:
  - **Preview:** each **face** (weight and style) in the font, large. **Sample text** and **Size**
    above it change the text and the size until you close the panel.
  - **Faces:** weight and style, variable or not, the formats, the status per view (loaded,
    loading, unused, failed), `font-display`, file size and whether it is preloaded.
  - **Use:** where the family is used per view, and what Chromium **really rendered** against
    what the page declares - *as declared*, *fallback* (another font drew the text), or *some
    glyphs from* another font (a subset without umlauts, for example), for a family whose
    rendering Chromium reported.
  - **Findings** of the family.
- **Sizes per breakpoint:** the font size of each text role (headings, paragraphs, list items,
  form fields, ...) in every view, with jumps marked and **not scaled** in a column of its own for
  headings that do not grow between the narrowest and the widest view.
- **Click a family** to outline every element set in it in every view; **Clear marks** removes the
  outlines.
- **Check** sends the findings to the [Findings panel](checks#run-the-checks); **Export** writes the font
  list (below); **Refresh** reads the views again.

**How the preview gets the font.** The panel has no network. For a web font, a view that loaded
the file reads it again from the browser's cache and hands it to the panel in parts; only a file
the page itself loaded is read, and none larger than **Largest preview file**. An installed font is
shown by its name. Where there is no preview, the line says why: the file is larger than the
limit, the page did not load it, the view could not read it again (its server or the page refuses
it), the face names no file, no Chromium view loaded it, or the browser could not read it.

**File sizes** come from the page's Resource Timing. A font from another host that sends no
`Timing-Allow-Origin` header shows no size.

**Peek** shows the same for one element: [Peek](inspecting)'s *Rendered* row notes when the
declared font is not rendered, or only partly.

## Findings

`Ctrl+Shift+Space K F`, the panel's **Check** and `checks_run` report:

| Area | Finding |
| --- | --- |
| Privacy | A font loaded from Google Fonts, Adobe Fonts or another host: every visit sends the visitor's address there (a GDPR risk). Hosts in **Allowed font hosts** are not reported. |
| Performance | No `font-display`; not WOFF2; a font of the first screen not preloaded; an unused `@font-face`; too many weights of one family (more than 4); a large font file (over 100 KiB) |
| Readability | Text under 12 px; form field text under 16 px in views up to 1024 px wide (iOS zooms in); a line height under 1.2 |
| Rendering | The declared font is not rendered; characters drawn by a fallback font |
| Across views | A heading (`h1` to `h3`) that grows less than 1.15 times from the narrowest to the widest view |

## Export

**Export** in the panel, or `fonts_export`, writes the font list of the views to
`.rbrowser/out/fonts/fonts.json` and `fonts.csv` (a row per family and view).

## Settings

Under **Checks › Fonts** ([reference](settings#fonts)): allowed font hosts (a host such
as `fonts.gstatic.com`, or `*.example.com` for a domain and its subdomains), the smallest text
(12 px), the smallest form field text (16 px), the smallest line height (1.2), weights per family
(4), the largest font file (100 KiB) and the heading growth (1.15). For the preview:

| Setting | Default | What it does |
| --- | --- | --- |
| **Largest preview file** (`fonts.previewMaxKb`) | 1024 KiB | Font files up to this size (16 to 4096 KiB) are shown as a preview; a larger one says why it is missing |
| **Preview text** (`fonts.previewText`) | `Aa Bb Cc 0123 - The quick brown fox jumps over the lazy dog` | The sample text set in each font |
| **Preview size** (`fonts.previewSizePx`) | 24 px | The size of the large preview (10 to 96 CSS px) |

## MCP

- `fonts_list`: everything the panel shows; `rendered: false` skips the rendered fonts, `budget`
  cuts the lists to fit.
- `fonts_check`: the findings with a count per rule.
- `fonts_mark`: outlines the elements set in a `family` (optionally one `weight` and `style`) in
  the views; `clear` removes the marks.
- `fonts_export`: writes `fonts.json` and `fonts.csv`.
- `fonts_preview`: one part (40 KiB, base64) of a font file a view loaded, read again in that view
  from the browser's cache - the panel's preview; `view` and `src` name the file, `offset` the
  part, `done` says whether more follow. Only a file the page itself loaded, none above
  `fonts.previewMaxKb`.

See [MCP tools](mcp-tools).

## Limits today

- **Chromium views only:** Firefox and WebKit views are listed as unsupported; in a check run
  they are [skipped for the engine](checks#while-the-checks-run), never reported clean.
- A layout shift caused by swapping in a web font is not measured yet.
