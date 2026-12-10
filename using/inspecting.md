# Peek, Web Vitals and the JSON/XML viewer

## Peek: inspect on Alt+hover

Hold **Alt** and move the mouse over an element: a tooltip shows its tag, id and classes, its size
in CSS and device pixels, its colours and the **WCAG contrast** with the level it reaches (AA,
AAA, large-text rule included), the declared and the rendered font, the box model (margin,
border, padding, content, also drawn in colour), and its accessibility role and name. The same
element is **outlined in every other view** where it exists.

- **Alt+click** locks the tooltip, with a **Copy** button for its data; **Esc** or a click
  elsewhere releases it.
- A background image or gradient behind the text makes the contrast "uncertain": its colour
  cannot be known from styles alone.

| Keys | Command |
| --- | --- |
| `⌘ D P` | Switch Peek on or off in every view |

`⌘` is the leader `Ctrl+Shift+Space`.

**Settings** under **DevTools & Debugging › Peek** ([reference](settings#peek)): Peek
on or off, the **modifier key** (Alt, Ctrl or Shift; it applies to pages loaded after the
change), outlining in every view, showing the box model.

**MCP:** `peek_inspect` answers the tooltip's data as JSON for a CSS `selector` or a viewport point
`x`/`y`, in one view or all.

**Limits today:** the rendered font, role and name come from Chromium; the outline in the other
views and the font fallback have not been checked live yet.

## Web Vitals and resources

Each view measures its **Web Vitals** - LCP, CLS, INP, FCP and TTFB - and shows the Core Web
Vitals LCP, CLS and INP in its [vitals bar](grid-and-views#the-vitals-bar) under the view,
each with the shape of its rating (circle good, square needs improvement, triangle poor), not
only a colour: `● LCP 1.84 s`. A layout shift or a late LCP element that happens in one
breakpoint only shows up there. Hover for all five vitals with their ratings in words; **click**
to mark the element behind the worst-rated vital in the view (the LCP element, the layout shift
sources). A navigation inside a single-page app starts a new measurement. **Vitals bar under
every view** (`ui.viewFooter.vitals`, Layout › Grid, on, `⌘ O W`) shows or hides the bar;
switching the bar on with `⌘ O W`, ≡ › View or a menu's check entry also switches measuring on
when it was off.

Beside them, each Chromium view shows its **CPU share and JS memory**, read every two seconds; a
view above the warning limits says so in its vitals bar (`▲ CPU high`, `▲ Memory high`) and is
logged.

| Keys | Command |
| --- | --- |
| `⌘ D C` | Measure the Web Vitals or stop measuring |
| `⌘ O W` | Show or hide the vitals bar under every view |
| `⌘ D R` | Show or hide CPU and memory per view |

**Settings** under **DevTools & Debugging › Web Vitals & resources**
([reference](settings)): Web Vitals on or off, the rating thresholds per metric
(web.dev's by default), resources on or off, the memory warning (500 MB) and the CPU warning
(50 % for five seconds).

**MCP:** `view_metrics` answers every view's vitals with rating and element, and its resources; a
missing value says why (not measured yet, not supported by the engine, switched off)
([MCP tools](mcp-tools#view_metrics)).

**Limits today:** Firefox and WebKit views give the vitals their engine supports and no
resources; a vital the engine never measures (CLS in Firefox) is left out of the vitals bar, and a
WebKit view, which measures none, shows no vitals bar. Views that share one renderer process are not shown as such.

## JSON/XML viewer

A JSON or XML document opened in a view - an API answer, a `sitemap.xml`, an RSS or Atom feed - is
shown as a **collapsible tree** instead of plain text.

- **Filter** by text, by JSONPath (`$.items[*].id`) or by XPath (`//url/loc`).
- **Copy value** and **Copy path** of a node; **Expand all**, **Collapse all**.
- Switch between **Tree**, **Raw** and **Formatted** text.
- Invalid JSON shows the line and column of the error.
- The tree works from the keyboard: arrow keys move and open or close nodes, `Page Up`/`Page
  Down`, `Home`/`End` jump, `Enter` or `Space` toggles.

| Keys | Command |
| --- | --- |
| `⌘ V J` | Switch the active view between tree and raw text |

**Settings** under **DevTools & Debugging › JSON/XML viewer** ([reference](settings)):
on or off, the largest document (20 MiB, which the notice writes as `21.0 MB`; a larger one stays
plain text with a notice naming its size and the limit), open as
tree or raw, the levels open at first, light, dark or automatic colours, and **Also in Firefox
views**.

**MCP:** none - the viewer only presents the document; an agent reads responses with
`network_requests`.

**Limits today:**

- Plugins reach Chromium views only, so **Also in Firefox views** has no effect yet.
- While the viewer shows a document, its own element is part of the page's DOM.
