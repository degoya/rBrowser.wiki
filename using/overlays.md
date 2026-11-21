# Overlays, rulers and guides

Overlays draw on top of the page in every view at once, so a layout bug that appears only in one
breakpoint stands out. They are drawn in the plugin's own isolated world and never synchronised
as input, and the page cannot see them.

## Debug overlays

Every overlay is a switch for all views. The **Overlays** panel (`⌘ X P`, tab "Overlays") groups
them in four cards - **Layout**, **Elements by selector**, **Accessibility** and **Page content** -
each overlay's options beside its switch, and **All overlays off** in its header.
**Shift-click** a switch to change only the active view. `⌘` is the leader `Ctrl+Shift+Space`.

| Keys | Overlay | What it shows or does |
| --- | --- | --- |
| `⌘ O F` | **Overflow detector** | A view that scrolls sideways is framed yellow, the elements causing it red with their overhang in px (also logged), elements as wide as `100vw` blue |
| `⌘ O H` | **Element highlight** | Every match of a CSS selector, in every view; the panel takes the selector, the arrow keys step through the matches, and it shows the count per view |
| `⌘ D O` | **Layout outlines** | A frame around every element, or only flex and grid containers |
| `⌘ O Z` | **Stacking contexts** | Each stacking context labelled with its `z-index` and why it is one |
| `⌘ O S` | **Unneeded scrollbars** | A scrollbar shown for content that overflows by only a few pixels |
| `⌘ O E` | **Text spacing** | Applies the WCAG 1.4.12 spacing (line height, paragraph, letter and word spacing) and marks text that is clipped or overflows |
| `⌘ O A` | **Target size** | Interactive elements smaller than the minimum (24 px, WCAG 2.5.8 with its spacing exception) |
| `⌘ O M` | **Small text** | Text below the small text limit (12 px) |
| `⌘ O K` | **Focus tracking** | A ring on the focused element |
| `⌘ O V` | **Forced state** | Forces `:hover`, `:focus`, `:active`, `:focus-visible`, `:focus-within` or `:visited` on the selector's element |
| `⌘ O L` | **Content chaos** | Makes every text longer or shorter (factor 2 doubles it) to test how the layout copes |
| `⌘ O P` | **Placeholdifier** | Shows text and images as blocks, to see the layout alone |
| `⌘ D 1` | **CSS off** | Reverts the page's style sheets (optionally inline styles too) |
| `⌘ D 2` | **JavaScript off** | Disables scripts and reloads the view |
| `⌘ D 3` | **Images off** | Hides the page's images and CSS background images |
| `⌘ O T` | **Tab order** | The keyboard tab order numbered in every view and compared across views; see [Tab order](#tab-order) |
| `⌘ O X` | **All off** | Switches every overlay off |

**Findings:** while target size, small text, text spacing, unneeded scrollbars or the tab order
are on, their hits also go to the Findings panel (`overlays.reportFindings`, see
[Checks and findings](checks)).

The overlays that were on come back when the project opens again (`overlays.restoreOnStart`).

**Settings** under **DevTools & Debugging › Overlays**
([reference](settings#overlays)): the re-check delay while the page changes, marking
`100vw` elements, outlining containers only, the four colours (overflow, its cause, `100vw`
elements and the highlight; `#rrggbb`, each with the colour picker of the
[settings window](settings-window#fields)), the target size (24 or 44 px for WCAG
2.5.5), the small text limit, the scrollbar tolerance, the content chaos factor, whether CSS off
includes inline styles, and reporting findings.

**MCP:** `overlay_set` switches any overlay (`overlay`, `enabled`, `options`; `"all"` with
`enabled: false` switches all off) for all views, a view, or `"active"`, and answers the matches
or hits per view, with `count` (all of them) and `shown` (those in the answer).

**Large pages.** On a page with very many hits - hundreds of stacking contexts, say - an overlay
draws and answers as many as fit, and the panel says how many: *Stacking contexts: 1500 of 2345
shown*. The tab order is capped the same way. `overlay_overflow` measures horizontal overflow per view (scroll width, client
width, the causing elements). `overlay_state` answers what is on.

**Limits today:**

- Forced state and JavaScript off need Chromium; so do all overlays, as plugins reach Chromium
  views only.
- There is no Overlays menu in the toolbar, and the highlight's match count is in the panel, not
  in the views' labels.
- Images off hides images in the page; it does not stop them from loading.

## Tab order

`Ctrl+Shift+Space O T` (or the switch **Tab order** in the Overlays panel) numbers every stop of the
keyboard's tab order in every view and joins them with lines, so a responsive layout whose tab
order breaks at one breakpoint stands out without tabbing through each size. The order is walked
as the browser walks it: positive `tabindex` first, then the document order; open shadow roots
(slots included) and same-origin iframes in place; `inert`, disabled and hidden elements left out.

| Colour | Means |
| --- | --- |
| Blue marker | A stop in the tab order |
| Orange marker and line | A stop reached by a **jump against the reading order** - up, or back along a row (a block moved with CSS `order` or grid placement) |
| Red marker | A stop with a **warning**: a positive `tabindex`, or a focusable element nobody sees (size 0, `opacity: 0`, off-screen, clipped - a closed mobile menu, for example) |
| Orange ring, "tab n" | **Live mode:** the element focused in one view |

A white ring with a dark edge keeps markers and lines visible on light and dark pages. The
answer also warns about a stop far from its place in the visual order.

**Reading order arrows:** **Tab order reading arrows** (`overlays.tabOrder.readingOrder`) draws
the reading order - the source order, which screen readers follow - as dashed violet arrows
**Beside the tab order** or **Instead of the tab order lines** (default **Off**). An element that
shows before the one before it in the source (CSS `order`, grid placement, a reversed flex
direction, absolute positioning) is framed in pink, and the arrow to it too (WCAG 1.3.2).
Right-to-left content reads from the right; stops nobody sees and fixed or sticky ones are left
out. Elements overlapping by up to `overlays.tabOrder.readingTolerancePx` CSS px (4) still count
as one before the other - the same rule as the [outline's Reading order](devtools-panels#breakpoints-and-reading-order).

**Live mode:** press **Tab** in one view and the same element is ringed in every view, without
moving the focus there (`overlays.tabOrder.live`).

**Compare the views:** the Overlays panel's **Tab order across views** lists the elements only some
views reach (with the views that do and do not) and the elements the views reach at another
place, with their number per view - or says that every view tabs through the same elements in
the same order. It needs at least two views.

**Findings:** a positive `tabindex` and a focusable element nobody sees also go to the findings
window while `overlays.reportFindings` is on.

**Settings** under **DevTools & Debugging › Overlays** ([reference](settings#overlays)):
**Tab order lines** (on), **Tab order live mode**, **Tab order includes iframes** (same-origin
iframes walked into; off, each iframe is one stop), **Tab order reading arrows** and **Reading
order tolerance (px)**.

**MCP:** `overlay_set` with `overlay: "tab-order"` switches it. `overlay_tab_order` measures the tab
order of each target view and answers the ordered list (`index`, `selector`, `path`, `tabindex`,
`rect`, `warnings`) and the differences between the views (`onlyIn`, `moved`, at most 25 each,
with the full counts).

**Limits today:** a cross-origin iframe is always one stop; at most 500 stops are drawn per view;
the overlay shows the order, it does not repair it; Chromium views only, like every overlay.

## Rulers and guides

Rulers along the edges of every view in the page's CSS pixels, guides dragged out of them, a
column overlay per breakpoint and a baseline grid - the same in every view.

| Keys | Command |
| --- | --- |
| `⌘ O R` | Show or hide the rulers |
| `⌘ O G` | Show or hide the baseline grid |
| `⌘ O C` | Show or hide the column overlay |

- **Guides:** drag one out of a ruler. A vertical guide counts in px from the left, px from the
  right, or per cent of the page's width (for fluid layouts; **Unit of a new vertical guide**);
  a horizontal one in px from the top. Hold **Shift** while dragging to snap to `snapPx` (8 px).
  **Double-click** a guide to remove it. A guide dragged in one view appears in all of them.
- **Column overlay:** per breakpoint id - columns, gutter, margin, max width and alignment, or a
  template (`bootstrap`, `tailwind`) - and `*` for every other breakpoint.
- **Baseline grid:** lines every `lineHeight` px from an offset.
- **Colours:** the ruler bar, its ticks and numbers, the guides, the columns' fill, the columns'
  edges and the baseline grid each have a colour with its opacity - `#rrggbb`, or `#rrggbbaa`
  where the last two digits are the opacity (`#00a2ff59` is a light blue at about 35%). The
  defaults are a light ruler bar, blue guides, see-through pink columns without an edge and a
  light blue baseline grid. Every view follows a changed colour at once, without a reload.

The **Rulers and guides** panel (`⌘ X P`) does all of this from the keyboard: a switch per layer
(**Rulers**, **Column overlay**, **Baseline grid**), the guides as rows with their axis as a badge, unit,
position and a remove action, pick lists for the breakpoint, the template and the alignment. Add,
move and remove guides, set the columns per breakpoint and the baseline grid, pick your own
colours (**Colours**: a swatch button opens a colour picker with an opacity slider, the hex field
beside it takes a value typed; the picked colour applies when the picker closes), and **Reset to
the shared settings**, which drops your own guides, setups and colours. Every change applies at once - there is no Apply button; Enter in a field applies it
too - and setting up the column overlay or the baseline grid switches it on. An empty column field
shows the chosen template's value as its placeholder. A change that fails says why in a sentence.

The rulers ask each view for one drawing at a time and nothing while they are hidden, so a busy
grid never fills the views' consoles with `busy` or `timed_out`; a failure goes to the
rBrowser log (and, with `console.showRbrowserMessages`, to the [shared console](devtools-panels#console)),
never to the page's console.

**Shared and personal:** set guides, columns and colours at project scope in **Settings ›
DevTools & Debugging › Rulers** to share them with the team (`rulers-guides.guides`,
`rulers-guides.columns`, `rulers-guides.colors.*`), or at user scope as your default for every
project. What you drag or type yourself is kept in
`.rbrowser/out/rulers-guides/state.json` (out of Git) and wins until you reset.

**Settings** ([reference](settings#rulers)): rulers shown at start, the unit of a new
vertical guide, the snap step, the shared guides, the column overlay per breakpoint, the
baseline grid's line height and offset, and the six colours (`colors.ruler`, `colors.ticks`,
`colors.guide`, `colors.columnFill`, `colors.columnEdge`, `colors.baseline`). A colour setting
shows a swatch button that opens a colour picker in a popover, with an opacity slider, beside its
hex field ([Settings window](settings-window#fields)).

**MCP:** `rulers_set` sets guides, columns, the baseline grid, your own colours (`colors`:
`{ruler, ticks, guide, columnFill, columnEdge, baseline}`, each `#rrggbb` or `#rrggbbaa`) and
what is shown, and answers the state; without arguments it only answers the state. The shared
colours are settings: `settings_set` with `rulers-guides.colors.<element>`.

**Limits today:** there is no button to save your own guides into the project config; copy them
into the project setting `rulers-guides.guides` by hand.
