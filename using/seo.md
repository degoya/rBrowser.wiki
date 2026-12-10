# SEO check

The SEO check holds a page to the essentials of search engine optimisation and compares what a
crawler gets with what your views render. Its findings go to the Findings panel with every other
check ([Checks and findings](checks)).

## Run it

| Keys | Command | What it checks |
| --- | --- | --- |
| `⌘ K S` | SEO check of the page | The page of the views, raw and rendered |
| `⌘ K H` | SEO check of the page's hreflang set | The page's language versions |
| `⌘ K P` | SEO parity of the views | The views against each other |
| `⌘ K W` | SEO check of the site's llms.txt and security.txt | The two files of the page's site only |
| `⌘ K G` | Social previews of the page | Opens the **SEO** panel with the search result and link previews ([below](#search-result-preview)) |
| `⌘ K K` | Run every check | The SEO check together with the others |

`⌘` is the leader `Ctrl+Shift+Space`. Each run also writes a report to
`.rbrowser/out/seo/<run>/report.html` and `report.json`: the pages, the findings, and the image
list with each image's alt text.

Behind [Basic auth](sessions-and-environments#checks-that-fetch-the-page-themselves) the
check's own requests are signed in with the environment's stored credentials; without them it
says the page asks for a sign-in rather than judging the sign-in page.

## What it checks

Every page is read three times: the **raw response** (status, redirects, headers), the **raw
HTML**, and the **rendered DOM** of a view. What only JavaScript adds or changes is a finding of
its own (raw HTML and rendered DOM differ).

| Group | Findings |
| --- | --- |
| Indexability | Status other than 200, redirects and broken redirects, `noindex` in a meta tag or the `X-Robots-Tag` header, blocked by `robots.txt` |
| Canonical | Missing, several, relative, pointing elsewhere, or to a page that cannot be indexed |
| Meta | Title and meta description missing, several, too short or too long, used by another page; no `html lang`, viewport or charset |
| Headings | No `h1`, several, a level skipped |
| Social and structured data | Open Graph basics missing, JSON-LD that is no valid JSON |
| Social (`seo.social`) | The share image (`og:image`) relative, not reachable, no image or an SVG, smaller than 1200 x 630, not 1.91:1; `twitter:card` missing or no type X knows; `og:url` is not the canonical; a chosen platform that shows the card small although `twitter:card` asks for a large one, with the reason (`social.card_small`, information) |
| llms.txt and security.txt (`seo.wellknown`) | No `/llms.txt`, or one that is not in the [llmstxt.org](https://llmstxt.org) format (H1 first, a summary as a blockquote, sections of links) or links pages that do not answer; no `/.well-known/security.txt` (RFC 9116), or one without `Contact` or `Expires`, expired or expiring more than a year ahead, not served over HTTPS or not as `text/plain`, or only at `/security.txt` |
| Microdata and RDFa (`seo.microdata`) | An item without a type, a type schema.org does not know, a required property missing for common types (Product, Article, BreadcrumbList, Organization, FAQPage and others), a value that contradicts the page's JSON-LD for the same thing |
| Head order (`seo.head`) | `<meta charset>` not first or not within the first 1024 bytes, the viewport or `<title>` after the first loaded resource, a `preconnect` after the resource it is for, a synchronous script before the CSS, head elements that end up in the body; a rendered head ordered differently from the raw HTML |
| Site | No sitemap in `robots.txt`, sitemap not reachable |
| Images (`seo.images`) | Alt missing, empty on a content image, a file name, a placeholder ("image", "logo"), "image of ...", too long, repeating the text next to it, in another language, duplicated; image maps, image buttons, linked images and inline SVGs without a name; background images that may carry content |

A missing alt text, a nameless link and a missing `html lang` share their finding with the
[accessibility check](checks#accessibility-axe), so the Findings panel shows each once.

The page's schema.org data as a tree, held to the whole schema.org vocabulary and the rich
results' needs, is in the [Structured data](structured-data) panel. While that plugin is
active, it reports an item without a type or with a type schema.org does not know, a missing
required property and JSON-LD that is no valid JSON, and the SEO check leaves those findings out
(`microdata.type_missing`, `microdata.type_unknown`, `microdata.required_missing`,
`structured.jsonld_invalid`); a value that contradicts the page's JSON-LD stays the SEO check's.

**A small crawl:** over MCP (`scope: "crawl"`) the check follows the page's links on the same
site, up to `seo.maxPages` pages (10), at most four requests a second, and leaves out what the
site's `robots.txt` disallows. Duplicate titles and descriptions are found across the crawl.

`llms.txt` and `security.txt` are fetched once per site and run. A page your server answers with
HTML under those addresses (a single-page app's fallback) counts as missing; `security.txt` over
plain HTTP on a local dev server is no finding. The head order is checked in the raw HTML, as a
crawler gets it.

## Search result preview

How does the page look as a Google search result? Above the social cards, the **SEO** panel
shows it once for **Desktop** and once for **Mobile**: the favicon, the site name, the URL as a
breadcrumb (`example.com › docs › page`, the path decoded, the query left out), the title and the
description. It is drawn in the panel's own style, light or dark with the panel, without the
search engine's logo or font.

- **The texts.** The title is the page's `<title>`, else `og:title`; the description its meta
  description, else `og:description`. The site name is `og:site_name`, else the domain without
  `www.`. The favicon is the page's `icon` or `apple-touch-icon` link, else `/favicon.ico`,
  fetched once; without one, or when it cannot be shown, the preview shows a neutral globe and
  says why.
- **Cut by width, as the search cuts.** The search cuts by pixels, not characters, so the panel
  measures each text and cuts it at a word end with an ellipsis: on the desktop the title in one
  line of 600 px and the description in two; on mobile (a 360 px phone, 328 px for the text) the
  title in up to two lines and the description in up to three. Under each preview it says the
  characters and the width of the title and the description against the limit, and what was cut;
  the whole text is in the tooltip. The search changes these limits without notice, so they are
  marked as checked on a date.
- **What is missing.** Without a title or a meta description the preview says so - the search
  then makes its own or shows a passage of the page. A page that says `noindex` is marked: it does
  not show in the search like this.

**Search result preview** (`seo.serpPreview`, [below](#settings)) chooses the previews: **Desktop
and mobile** (`both`, the default), **Desktop**, **Mobile** or **Off**.

## Social previews

How does a link to the page look when someone shares it? `⌘ K G` opens the **SEO** panel with one
preview card per platform - by default **Facebook, X, LinkedIn, Slack, WhatsApp, Discord and
iMessage** - each with the title and description cut where that platform cuts them and the share
image with its real size. The panel's header says how many platforms it shows ("7 platforms") and
has **Refresh**.

**Which card.** A platform picks its card itself, so the panel picks it the same way from the
page's facts - `twitter:card`, the share image's real width and height, its file size - and says
why in a sentence under the card:

| Platform | Large card when | Rule |
| --- | --- | --- |
| Facebook | the image is at least 600 x 315 | Documented rule |
| X, Slack, Discord | `twitter:card` is `summary_large_image` | Documented rule |
| LinkedIn | the image is at least 401 px wide | Documented rule |
| WhatsApp | the image is at least 300 px wide, at most 4:1 and under 600 KB | Documented rule |
| iMessage | the image is at least 150 px wide | Documented rule |
| Mastodon | the image is wider than high | Rule from the client's code |
| Bluesky | always, when there is an image | Rule from the client's code |
| Signal | both sides at least 200 px and not nearly square | Rule from the client's code |
| Telegram, Microsoft Teams, Threads | no published rule | Unverified |

Each card shows the chosen variant as a badge (**Large image card**, **Small image card**, or
**Text only** when the page has no share image), the reason ("The share image (400 x 400) is
below 600 x 315.", "twitter:card is summary_large_image."), the rule's standing as a badge
(**Documented rule**, **Rule from the client's code**, **Unverified**) and **Open the rule's
source**, which opens the platform's documentation or code where **Open links in** says, only
when you click it. **How it would look large** (or **small**) shows the other variant below
the chosen one, which stays. Where no rule is published, or the image's size is not known (it did
not load, or it is an SVG), the card shows **both variants** and marks them.

**Platforms.** Telegram, Microsoft Teams, Mastodon, Bluesky, Threads and Signal can be added with
**Preview platforms** (`seo.social.platforms`, [below](#settings)); Settings lists them by their
ids for now (`imessage`, `teams`, …). Pinterest is left out: a pin is the image itself, there is
no link card to preview. Videos and players are not simulated; such a page gets the card its
`twitter:card` or image size gives.

The texts come from the raw HTML, as the platforms' crawlers run no JavaScript: Open Graph first,
then the Twitter tags, then the page's `<title>` and description (X reads the Twitter tags
first). The lengths, the rules and their sources are kept in a versioned data file; X and
Discord publish their lengths, the other cuts are rBrowser's observations, and a platform with no
known cut shows the text whole. The panel asks for an answer as large as the
[panel message limit](plugins#when-a-plugin-misbehaves) (`plugins.panelMessageMaxBytes`,
4 MiB), so a share image of a few hundred KB shows on the cards; only a larger one is replaced by
a note with its size.

The panel shows a preview; it does not ask the platforms' own preview tools.

## hreflang

`⌘ K H` checks the page's **language set** from all three sources - the `<head>`, the `Link`
header and the XML sitemap's `xhtml:link` entries - and reports:

- invalid codes (with the correction), a code or URL used twice, sources that contradict each
  other or miss a code;
- no `x-default` (`seo.requireXDefault`), no self reference, missing **return links** (the
  report shows them as a matrix), locales you expect but the set lacks (`seo.locales`);
- targets that do not answer 200, redirect, are relative, cannot be indexed or are canonicalised
  elsewhere;
- with `seo.hreflang.checkContentLanguage`, pages whose text is in another language than their
  hreflang says.

## Parity of the views

With mobile-first indexing, what only the desktop layout shows does not count. `⌘ K P` compares
every Chromium view showing the page with a **reference view** (`seo.parity.reference`: the
narrowest view, or a breakpoint or view label): title, `h1`, canonical, hreflang, the JSON-LD
types, and the visible main text (at least `seo.parity.textSimilarity`, 0.9, alike). A
difference is a finding on the differing view, with both values and both breakpoints.

## Settings

Under **Checks › SEO** ([reference](settings#seo)), project, local or user: pages of a
crawl, shortest and longest title and meta description, longest alt text, placeholder words,
largest decorative image (may have an empty alt), rules switched off or given another severity
(`seo.rules`, a rule id or a group such as `images`), ignored findings, expected locales, require
`x-default`, check the text's language, the parity reference view and the least text similarity.

The groups of 0.8:

| Setting | Default | What it does |
| --- | --- | --- |
| **Check social tags** (`seo.social.enabled`) | on | The `social` group |
| **Preview platforms** (`seo.social.platforms`) | the first seven | The platforms the panel shows: `facebook`, `x`, `linkedin`, `slack`, `whatsapp`, `discord`, `imessage` by default; also `telegram`, `teams`, `mastodon`, `bluesky`, `threads`, `signal`. Empty shows all |
| **Least share image width / height** (`seo.social.imageMinWidth`, `imageMinHeight`) | 1200 / 630 | A smaller share image is reported |
| **Check llms.txt and security.txt** (`seo.wellknown.enabled`) | on | The `wellknown` group |
| **llms.txt links checked** (`seo.wellknown.maxLinks`) | 20 | Links of `llms.txt` fetched to see they answer (0 to 50) |
| **Check Microdata and RDFa** (`seo.microdata.enabled`) | on | The `microdata` group |
| **Check the head order** (`seo.head.enabled`) | on | The `head` group |
| **Search result preview** (`seo.serpPreview`) | `both` | The search result previews the panel shows: `both`, `desktop`, `mobile` or `off` ([above](#search-result-preview)) |

## MCP

`seo_check` runs a check: `url` (default: the view's page), `scope` (`page`, `crawl` or
`hreflang`), `maxPages`, `parity: true`, and `groups` to run only some groups (for example
`["wellknown"]`, `["social", "head"]`). It answers the findings in short and the report's path.

`seo_social_preview` answers the previews as data: per platform the cut title and description
(with the full text and the tag each came from), the chosen card layout, the other variant, whether
both are shown (`unsure`), the reason, the rule's standing and source, and the share image.
It also answers the search result preview as `serp` - title, description, site name, breadcrumb,
favicon and `noindex`, with the pixel limits per device (unverified) - whatever
`seo.serpPreview` says.
`budget` (4096 to 4194304 bytes, default 60000) caps the answer with its inlined images: an
agent gets only small images inline unless it asks for more.

## Limits today

- The check fetches **public addresses only**. Your local development server is reachable only in
  a [trusted workspace](workspace-trust) and when it is the project's `startUrl` or one of
  its environments.
- Gzipped sitemaps are not read.
- Parity and the rendered DOM need Chromium views.
- The SEO panel shows only the search result and social previews; read the other findings in the Findings panel
  or the HTML report.
- The command line `rbrowser seo` does not exist yet.
