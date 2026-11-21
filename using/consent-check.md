# Consent check

Which other sites does a page reach, and which cookies and storage keys does it set, **before**
a visitor has made any consent choice - and what is left after **Reject all**? The consent check
answers that as a technical pre-check for privacy rules such as the GDPR and the German TDDDG. It
comes with the first-party plugin `consent-check`; its findings also go to the Findings panel
with every other check ([Checks and findings](checks)).

> **A technical pre-check, no legal advice.** It shows what the page loads and stores before a
> choice and after "Reject all", not whether that is lawful. The panel and every export say so.

## Run it

| Keys | Command | What it does |
| --- | --- | --- |
| `⌘ K Y` | `plugin.consent_check.check` | Checks the active view's page; the findings go to the Findings panel and the result to the **Consent check** panel |
| `⌘ K K` | `checks.run_all` | Runs it with every other check, reading the view as it is (below) |

`⌘` is the leader `Ctrl+Shift+Space`. The [page's context menu](grid-and-views#the-pages-context-menu)
has the check under **Checks ›** for the view you right-clicked. The panel's **Check the page**
does the same.

## A fresh session of its own

The command, the panel and MCP check the page in a **fresh, empty, temporary session** - never a
view's - so a consent given earlier in the views cannot hide anything. rBrowser loads the page
there, waits until it is quiet, and records:

- every request to **another site** (another registrable domain), by host and kind - script,
  pixel, font, iframe, style sheet, fetch, media file;
- every **cookie** with its name, domain and lifetime (or *Session*) - **never its value**;
- the **localStorage keys**.

With **Check after "Reject all"** on, it then clicks the **Reject all** button of a known consent
banner, records once more and shows the differences. Afterwards the session is deleted; the
views' cookies and storage stay as they were. The probe loads only public addresses and the
trusted project's own sites, unless a person allows any address
([Plugins](plugins#what-a-plugin-may-do)).

A run of every check (`⌘ K K`, MCP `checks_run`) does not open such a session: it reads the
target view as it is, read only, and says what that leaves out - a consent given earlier in that
view hides findings, and only the cookies sent to the page's own address are read.

## The panel

- **Before consent** - the consent banner found (or *No known consent banner found*), the
  **Requests to other sites** with host, kind and count, the **Cookies** and the **localStorage
  keys**. Hosts of your own are marked **Allowed**, cookies you named **Essential**.
- **After "Reject all"** - the same after the click, and what changed: hosts *Loaded only after
  "Reject all"*, hosts *Not loaded again*, *Cookies set after "Reject all"*, or *Nothing changed*.
- **Findings** - with their severity.

**Write the result to the out folder** saves it as `consent-check.json` under
`.rbrowser/out/consent-check/`.

## What it reports

| Rule | Finding |
| --- | --- |
| `request.before_consent` | Before any consent the page reaches another site (host, kind, number of requests) |
| `cookie.before_consent` | A cookie that is not essential is set before consent (name, domain, lifetime) |
| `request.after_reject` | After "Reject all" the page still reaches another site |
| `cookie.after_reject` | After "Reject all" a cookie that is not essential is newly set |

Session, CSRF and consent manager cookies are known as essential already. The rules' levels are
set in [Tune the rules](checks#tune-the-rules).

## Settings

Under **Checks › Consent check** ([reference](settings#consent-check)):

| Setting | Default | What it does |
| --- | --- | --- |
| **Hosts of your own** (`consent-check.allowHosts`) | none | Hosts counted as the page's own, such as your CDN: listed, but no finding. `cdn.example.com`, or `*.example.com` for a domain and its subdomains |
| **Check after "Reject all"** (`consent-check.rejectStep`) | on | Clicks the banner's **Reject all** in the check's own session and records again |
| **Essential cookies** (`consent-check.essentialCookies`) | none | Strictly necessary cookies of your own: listed as essential, no finding. A name such as `cart_id`, or a prefix such as `pref_*` |

## For AI agents

`consent_check` (`url`, the page of the target view without one; `export` also writes the result
to the out folder) runs the check in the fresh session and answers the requests, cookies (never
a value), storage keys, the differences after "Reject all", the findings, the notice and what
the capture could not see. `url` takes `http` and `https` addresses only. See
[MCP tools](mcp-tools).
