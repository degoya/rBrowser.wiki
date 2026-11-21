# Structured data

The **Structured data** panel shows the schema.org data of the page a view shows - every
JSON-LD block, Microdata item and RDFa item - as one tree, and checks it against the schema.org
vocabulary and against what the common rich results of Google Search need. It comes with the
first-party plugin `structured-data`; its findings also go to the Findings panel with every other
check ([Checks and findings](checks)).

## Open it

| Keys | Command | What it does |
| --- | --- | --- |
| `⌘ P U` | `plugin.structured_data.panel` | Shows the **Structured data** panel |
| `⌘ K T` | `plugin.structured_data.check` | Checks the structured data of the active view; the findings go to the Findings panel |
| `⌘ K K` | `checks.run_all` | Runs it with every other check |

`⌘` is the leader `Ctrl+Shift+Space`. The [page's context menu](grid-and-views#the-pages-context-menu)
has the check under **Checks ›** for the view you right-clicked, and the panel under **Panels ›**.

## The panel

At the top a choice of the view - **Active view** or a view by name - with the page's address and
the schema.org version the data is held to (**schema.org 30.1**). **Read again** reads the chosen
view's page again; **Send to the findings panel** sends the findings there. The rest is three
tabs:

- **Tree** - every item with its type, `@id`, where it comes from (JSON-LD block, Microdata or
  RDFa) and its properties, nested items under the property that holds them. An `@id` reference is resolved: **Show the
  node it points to** jumps to it; a reference outside the page is named as such. A node with
  findings carries a badge with their severity and number. A `@graph` block shows each of its entries as an
  item of its own.
- **Findings** - every finding with its severity (**Error**, **Warning**, **Note**) and message;
  **Show in the tree** opens the tree at its node.
- **JSON-LD** - each JSON-LD block as the page has it, raw; a block that is no JSON says why.

The panel reads the page as it is rendered, so JSON-LD added by a script is included. A page
with more than 500 nodes is read up to there and the panel says that the last ones are left out.

## What it checks

| Rule | Severity | Finding |
| --- | --- | --- |
| `jsonld.invalid` | Error | A JSON-LD block is no JSON |
| `jsonld.context` | Warning | A JSON-LD node without the schema.org context (`"@context": "https://schema.org"`) |
| `type.missing` | Warning | An item without a type |
| `type.unknown` | Error | A type schema.org does not have |
| `property.unknown` | Error | A property schema.org does not have |
| `property.domain` | Warning | A property not meant for its type |
| `property.range` | Warning | A value of a kind the property does not expect - a date, time, number, boolean, enumeration member or item of another type |
| `property.superseded` | Note | A property schema.org has replaced, with its replacement |
| `rich.required` | Error | A property the rich result needs is missing |
| `rich.required_any` | Error | None of the properties the rich result needs one of |
| `rich.recommended` | Warning | A property the rich result recommends is missing |

The rich-result rules hold Product, Article, BlogPosting, NewsArticle, BreadcrumbList,
Organization, FAQPage and their parts (ListItem, Question, Answer) to the properties a rich result
needs and recommends. The rule ids are under `structured-data.` in **Rule overrides**
(`checks.rules`), like every check's.

The [SEO check](seo) reads JSON-LD, Microdata and RDFa the same way for its own rules.

## Settings

Under **Checks › Structured data** ([reference](settings#structured-data)), project,
local or user:

| Setting | Default | What it does |
| --- | --- | --- |
| **Check rich results** (`structured-data.richResults`) | on | The `rich.*` rules; off checks the schema.org vocabulary only |
| **Mildest finding shown** (`structured-data.minSeverity`) | `info` | `info` (notes and above), `warning` (warnings and errors) or `error` (errors only); milder findings are neither shown in the panel nor sent to the Findings panel |

## MCP

`structureddata_inspect` (`target`, a view id; the active view when absent) answers the schema.org data of the page that view
shows: the tree, the raw JSON-LD blocks and the findings, each at its node. `budget` (4096 to
4194304 bytes) caps the answer; the raw texts of the blocks are dropped first.
