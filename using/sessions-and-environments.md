# Sessions and environments

## Environments

Most sites run in several places: on your machine, on staging, live. An **environment** names
one of them, and rBrowser switches every view between them while keeping the page you are on.

Define them in `.rbrowser/config.json` (**Settings › Project › Environments**, `environments`):

```json
"environments": [
  { "id": "local",   "url": "http://localhost:5173",       "color": "#2e7d32" },
  { "id": "staging", "url": "https://staging.example.com", "color": "#f9a825" },
  { "id": "live",    "url": "https://www.example.com",     "color": "#c62828" }
]
```

| Field | What it is |
| --- | --- |
| `id` | A unique name, shown in the toolbar |
| `url` | The environment's origin |
| `color` | Optional: the colour of the frame around the grid, as `#rrggbb` |

### Switching

Pick the environment in the toolbar's **Environment** pulldown
([Toolbar](toolbar#the-pulldowns)), or use the keys:

| Keys | Command | What it does |
| --- | --- | --- |
| `⌘ E 1` ... `⌘ E 9` | `environments.switch.1` ... `9` | The first to ninth environment of the config |
| `⌘ E E` | `environments.select` | The next environment in config order |

`⌘` is the leader `Ctrl+Shift+Space` (see [Keyboard shortcuts](keyboard-shortcuts)).
Both are covered by the MCP tool `environment_set`.

When you switch, **every view** loads its current page in the new environment: only the
environment's part of the address changes, the **path, query and hash stay**. On `local` at
`/products/42?x=1#top`, switching to `staging` opens
`https://staging.example.com/products/42?x=1#top` in every view. A view that shows no web page
(such as `about:blank`) opens the environment's URL itself.

### The colour frame

With a `color`, a thin frame in that colour runs around the grid, and the toolbar shows a swatch
of it beside the environment pulldown. Give live a warning colour and you always see where you
are.

### At start

rBrowser starts in the environment the start URL belongs to, else in the first one of the
config. Editing the environments while rBrowser runs keeps the current one when it still exists.

### Basic auth

A staging behind HTTP Basic auth asks for a user and password in every view and every session.
Store them once per environment and rBrowser answers the prompt itself:

1. **Set the Basic auth credentials of an environment…** (`⌘ E A`, main menu **Environments**)
   opens a bar over the toolbar: choose the **Environment**, enter **User** and **Password**,
   **Save**. The bar says **Credentials stored for <user>** or **No credentials stored** for the
   chosen environment; **Remove** deletes stored credentials and is off while none are stored; **Environments behind Basic auth…** opens the
   setting below.
2. List the environment under **Settings › Project › Environments › Basic auth**
   (`basicAuth.environments`). The project config names only the environment ids - never a user
   or password - so the team shares which environments need it, and each person stores their own
   credentials.

The same section of the settings shows, for each environment, its **Basic auth** switch and
**User** and **Password** with **Save** and **Remove** - the same store as the bar, so both show
the same state. Each row says **Credentials stored for <user>** or **No credentials stored**,
current after Save or Remove in either place; the password is never shown. The password field is never filled in. Renaming an environment in the settings
keeps its Basic auth: `basicAuth.environments`, its entry in Environment compare and the API
client's environment of the same name follow the new name.

The credentials are bound to this project and the environment's exact address (scheme, host
and port); they are never written to a project file. rBrowser answers with them only a `Basic`
prompt of that address, over https - http only on this machine -, never one of another host, a
subdomain, another port or a proxy. Environments with the same address share one sign-in, and
their rows in the settings say so ("Shared with staging, Production - same address"). A password
shorter than 4 characters is refused, since it could not be masked in the log; the values are
masked in the log, error messages and the diagnostics ZIP. MCP can neither read nor set them,
and `config_set` refuses `basicAuth`.

#### Where the credentials live

| System | Store | |
| --- | --- | --- |
| Windows | **Windows Credential Manager** | |
| macOS | **macOS Keychain**, a generic password of the service `rbrowser/basic-auth` | macOS may ask whether rBrowser may use the entry, or to unlock a locked keychain; the views wait for your answer. |
| Linux | The **Secret Service** of the desktop - **GNOME Keyring** or **KWallet** - in its default keyring | The Secret Service must be running. Without one (a server, WSL without D-Bus) **Save** fails with "no secret service is running"; nothing is ever written to a file instead. |

The bar and the settings name the store of your system.

#### Signing in

Chromium's own sign-in dialog is off; every sign-in prompt of a view reaches rBrowser:

- **An environment with stored credentials** listed under Basic auth: the stored user and password
  answer, in every view, without a question.
- **Any other prompt** - another site's, a proxy's, an environment without stored credentials, or
  credentials the server refused - opens rBrowser's **sign-in bar** in the toolbar strip, never in
  the page. It names the address (**Sign in to https://host:443**, or **Sign in to the proxy …**),
  the **Realm** and the views **Waiting**; enter **User** and **Password** and choose **Sign in**,
  or **Cancel** to see the server's own 401 page. A page asking over plain http on another machine
  says **Sent unencrypted: this address uses plain http.**
- **One question per address, realm and proxy**: every view waiting for it gets the one answer,
  and further questions wait behind it (**2 more waiting**). A popup asks in the bar of the view
  that opened it. The render views of a [sitemap capture](sitemap-capture) use stored
  credentials only and never ask. A question nobody answers is cancelled after 5 minutes.
- **Save for environment <id>** appears when the address is an environment's own address (https,
  or http on this machine): the answer is stored for that environment, as with `⌘ E A`, if its
  address has not changed meanwhile. Otherwise the answer is used once, for the session, and
  nothing is stored.
- **A refused answer** asks again, saying **The server refused the last user or password.** After
  three refused answers in a row in a view the request ends with the server's 401 page and the
  status bar says so; reload the view after half a minute to try again.

Each decision - answered from the store, asked, answered, cancelled - is a line in the log at
INFO with the environment, address, realm and reason, never the user, the password or the page's
URL, so a diagnostics ZIP shows why a view did or did not sign in.

#### Checks that fetch the page themselves

[Security headers](security-headers), the [SEO check](seo), the
[PWA check](checks#pwa-check), [HTML validation](checks#html-validation) of a page
asked for by address, the outline's [link check](devtools-panels#outline) and the
[sitemap capture](sitemap-capture) - finding the sitemap included - send requests of their
own beside the views. rBrowser signs those requests in with the stored credentials of
an environment listed under Basic auth as well, only for that environment's exact address
(scheme, host and port), over https or, over plain http, only to this machine - never for
another address or the target of a redirect. The plugin that sends the request never sees the
credentials.

Without stored credentials these checks say that the page asks for a sign-in (HTTP 401 or 407)
and judge nothing, instead of judging the sign-in page as the page.

[Lighthouse](checks#lighthouse) measures in a headless browser of its own. rBrowser hands
that browser the stored credentials of the page's exact address by the same rules, and the browser
answers only that server's sign-in question with them: another address, or a proxy that asks,
gets nothing. The credentials appear in no report, log or plugin. Without stored credentials the
Lighthouse check says that the page asks for a sign-in.

## Comparing environments

> **Built for 0.8, not accepted on Windows yet.** A panel for the results, a colour frame per
> cell and a split layout for the live comparison are *planned*; for now the run writes an HTML
> report.

Is staging the same as your machine? Is live? Two ways to find out, both over the environments
above:

| Keys | Command | What it does |
| --- | --- | --- |
| `⌘ E C` | `env.compare.live` | The active view's breakpoint once per environment, side by side and synced; again returns to your grid |
| `⌘ E R` | `env.compare.run` | A pixel-diff run: every environment × breakpoint, one image per pair |
| `⌘ E O` | `env.compare.report` | Opens the last run's report in the active view |

### Live, side by side

`⌘ E C` replaces the grid with one row: the active view's breakpoint once in each environment,
each on the page you were on under its own host. Sync stays on - click an internal link in one
view and every view follows **to the same path in its own environment**; a link to another host
is not rewritten. While the comparison shows, the colour frame around the grid is off. `⌘ E C`
again brings back your grid and environment.

### The diff run

`⌘ E R` captures the active view's page in **every environment and breakpoint** - in hidden views,
so the grid stays usable meanwhile - and compares every pair of environments per breakpoint pixel
by pixel. It waits like [Sitemap capture](sitemap-capture) does (load, a quiet network, the
selectors and banner selectors of **Settings › Capture › Sitemap**), plus **Extra wait**. Only
Chromium breakpoints are captured. One run at a time.

The results go to `.rbrowser/out/env-compare/<run>/`: the screenshots, a difference image per
pair, `report.json` and `report.html`. The run folder is named by the local time the run started
(UTC with **Time in file names**, `ui.fileNameTime`, Settings › General › Language). The report
works offline: a matrix of environment pairs × breakpoints with the share of differing pixels,
and per cell the two images side by side, a slider between them, the difference image, the
**Differing areas** (position and size in pixels) and a link to the page. `⌘ E O` opens it. The
same report compares one page across the browser engines:
[Compare the engines](engines#compare-the-engines).

### Settings

Under **Settings › Capture › Environment compare**, for the project or locally
([reference](settings#environment-compare)):

| Setting | Default | What it does |
| --- | --- | --- |
| **Environments** (`envCompare.environments`) | empty: all | The environments compared |
| **Breakpoints** (`envCompare.breakpoints`) | empty: all Chromium ones | The breakpoints of a diff run |
| **Colour threshold** (`envCompare.threshold`) | empty: `visual.threshold` | How different two pixels may be and still count as equal (0 to 1) |
| **Tolerated difference** (`envCompare.maxDiffPercent`) | 0 | The share of differing pixels, in percent, up to which two environments count as the same |
| **Full page** (`envCompare.fullPage`) | on | The whole page, not only the viewport |
| **Extra wait** (`envCompare.waitMs`) | 0 | A further pause before each screenshot, in ms |
| **Shots at once** (`envCompare.parallel`) | 4 | Hidden views working at the same time (1 to 8) |

### For AI agents

- `env_compare_live` shows or leaves the live comparison (`target`, `environments`, `enabled`).
- `env_compare` starts a diff run: `target`, `environments` (at least two), `paths` (`/about`, or
  a URL under an environment - another host is refused), `breakpoints`, `fullPage`, `threshold`. It
  answers at once with a `runId` and the folder.
- `env_compare_result` (`runId`, the latest when absent) answers the state and, per path,
  environment pair and breakpoint, `same`, `differs`, `sizeMismatch`, `failed` or `pending` with
  the share of differing pixels and the difference image; `report.json` also lists the differing
  areas.

See [MCP tools](mcp-tools).

## Sessions

By default every Chromium view shares **one session**: one set of cookies, cache and storage, so
a login in one view logs in every view. A **named session** gives views a set of their own - logged
in as `admin` in one view, as a customer in another, side by side.

```json
"sessions": ["default", "admin"],
"sessionColors": { "admin": "#c62828" },
"breakpoints": [
  { "id": "mobile",  "device": "iphone-15" },
  { "id": "admin-desktop", "width": 1440, "height": 900, "session": "admin" }
]
```

| Field | What it is |
| --- | --- |
| `sessions` | The named sessions (**Settings › Project › Sessions**); `default` always exists |
| `sessionColors` | Optional: the badge colour of a session as `#rrggbb`; a session without one gets a colour of its own |
| `breakpoints[].session` | The session of that breakpoint's view; `default` when absent |

A view in a named session shows a small **badge in the session's colour** beside its label;
`default` shows none.

### Changing a view's session

- `⌘ E S` (**Choose the session of the active view…**) opens a bar over the toolbar with a
  button per session, the current one marked; rBrowser recreates the view in the session you
  click and loads the page again. MCP: `session_assign`.
- `⌘ E K` (**Clear a session's data…**) picks the session the same way, with a button each, and
  asks before **Clear data** deletes its cookies, cache and storage; only the views of that
  session are logged out. MCP: `session_clear`.

### Login state

A login state - a session's cookies and the `localStorage` of the pages its views show - moves
between sessions and into [flows](playwright-flows#log-in-first) as a Playwright
`storageState` file:

| Keys | Command | What it does |
| --- | --- | --- |
| `⌘ E W` | `session.state_export` | Writes the login state of the active view's session to `.rbrowser/out/state/<session>.json` |
| `⌘ E I` | `session.state_import` | Loads `.rbrowser/out/state/<session>.json` into the active view's session |

The file holds session cookies: the status bar says so - keep it out of version control,
tickets and chat. It lives only under `.rbrowser/out/` (git-ignored by `rbrowser init`), readable
by you alone; a name that leaves that folder, a `.rbrowser` or `out` folder that is a link, or a
file reached through a link outside it is refused. The export takes the cookies and storage of
the project's sites only - the environments' and the start URL's - unless **Export every domain**
(`sessions.stateExportAllDomains`, a protected user setting under **Settings › Security &
Privacy › Sessions**, off) is on. An import leaves out the sites no view of the session shows.
Only a person exports or imports: MCP is refused both commands. Chromium views only.

### Sessions and sync

Sync runs across sessions as usual, with one exception: a form submit. With **One leader per
session** (`sync.leaderPerSession`, on) every session has a leader of its own, so a synced login
form is posted once per session - the `default` views log in as one user, the `admin` view as
the admin. Off, the active view alone submits, as without sessions. See
[Sync › Submit only once](sync#submit-only-once).

### After a restart

Sessions live on disk in rBrowser's local data folder for the project, so a login with a
persistent cookie survives a restart. **Session cookies** - cookies without an expiry date, which
many logins use - end when rBrowser closes, as in a browser. **Keep session cookies**
(`sessions.persistSessionCookies`, a user setting under **Settings › Security & Privacy ›
Sessions**, off) keeps them on disk too; it takes effect at the next start, and MCP cannot change
it.

Sessions are not a security boundary between projects: they only separate cookies and storage
inside the project's own profile. Firefox and WebKit windows have profiles of their own.
