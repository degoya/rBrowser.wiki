# Live CSS

The **Live CSS** panel is a CSS editor whose draft applies **in every view at once** as you type:
try a layout fix in every breakpoint side by side, then copy it into the project as a media query.
It comes with the first-party plugin `live-css`. The draft never changes the project's own files.

## Open it

| Keys | Command | What it does |
| --- | --- | --- |
| `⌘ P Q` | `plugin.live_css.panel` | Shows the **Live CSS** panel |
| `⌘ D L` | `plugin.live_css.toggle` | Switches Live CSS on or off; the status bar says which |

`⌘` is the leader `Ctrl+Shift+Space`. Both are in the palette.

## The panel

The draft is a list of **blocks**, each with its own CSS (with syntax colours) and its own
**Breakpoints**:

- **Every view** (none chosen) - the block applies in every view.
- Chosen breakpoints - the block applies inside the media query of their widths, so each view
  applies it by its own width, exactly as the copied CSS will read. A breakpoint covers the widths
  from its own up to one below the next wider breakpoint; the narrowest has no lower bound and
  the widest no upper one. With `md` at 768 px and the next at 1280 px, `md` is
  `@media (min-width: 768px) and (max-width: 1279px)`; neighbouring breakpoints chosen together
  join into one range.

**Add a block** adds one; **Remove block** asks first and keeps the others. **Copy as media
query** copies a block wrapped in the media query of its breakpoints. The **Apply** switch turns
the whole draft on or off without losing it. A block whose breakpoints are not in the grid says
so and applies nowhere.

The CSS goes into one stylesheet per view, adopted from the plugin's isolated world - the page's
scripts see no element and no script of it. After a navigation or a reload a view gets the draft
again at once (**Apply after a navigation**, `live-css.applyOnNavigate`). Chromium views only.

## Where the draft lives

In the project's `.rbrowser/out/live-css/`: `draft.json` (the blocks) and `draft.css` (the whole
draft as one stylesheet to copy). It is read and written only in a
[trusted workspace](workspace-trust); in an untrusted one the panel says so and edits
nothing. A draft holds at most 32 blocks and 30,000 bytes of CSS; a block whose braces do not
balance is refused, so no rule can leave its breakpoints.

## Settings

Under **DevTools & Debugging › Live CSS** ([reference](settings#live-css)):

| Setting | Default | What it does |
| --- | --- | --- |
| **Apply after a navigation** (`live-css.applyOnNavigate`) | on | A new document in a view gets the draft at once; off, it shows the page as it is until you change the draft or switch it on again - to compare a page with and without it |

## MCP

- `livecss_set` - `css` (one block) with `breakpoints` (none for every view), or `blocks` (the whole
  draft); either switches it on unless `enabled` is `false`. `enabled` alone switches it on or off.
  Without arguments it answers the draft: each block's media query and the text **Copy as media
  query** gives, and the grid's breakpoints with their widths. Since CSS can read page data out
  (attribute selectors with `url()`, `@import`), it runs only while **evaluate over MCP** is
  allowed (`mcp.allowEvaluate`, **Settings › Security & Privacy**).
- `livecss_clear` removes every block.

Both need a trusted workspace. See [MCP tools](mcp-tools).
