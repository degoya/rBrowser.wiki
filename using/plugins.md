# Plugins

Most of rBrowser's features beyond the grid and sync are plugins — the same kind of plugin you can
write yourself. A plugin can add commands with shortcuts, MCP tools, settings, panels, overlays
and checks.

## Where plugins come from

| Source | How | Trust |
| --- | --- | --- |
| **Built in** | Ship with rBrowser in its package; the ones you choose are installed ([below](#which-plugins-are-installed)) | Signed by rBrowser |
| **Installed by you** | **Settings › Plugins › Install** with a `.rbplugin` file | Signed; a new signing key is shown with its fingerprint for you to confirm |
| **From a catalog** | **Settings › Plugins › Catalog**: the official rBrowser catalog or a plugin repository you added ([below](#catalog)) | Signed, checked against the repository's signed index; you confirm what it may do and a new key |
| **From the project** | Checked into `.rbrowser/plugins/` by your team | Loaded only after you trust the project; the trust prompt lists what each plugin may do |

An AI agent cannot install or trust a plugin.

**Download the plugins.** Every rBrowser release has a second release beside it on GitHub,
**rBrowser plugins X.Y.Z** (tag `plugins-vX.Y.Z`): every first-party plugin as a signed
`<id>-<version>.rbplugin` and `SHA256SUMS` to check the downloads (`sha256sum -c SHA256SUMS`).
Install a package with **Settings › Plugins › Install**. A downloaded copy of a plugin that ships
with rBrowser loads in place of the shipped one only when it is newer and signed by the same key;
otherwise the shipped version loads. For a beta of rBrowser, take the plugins of the same beta
(`plugins-vX.Y.Z-beta.N`). There is no separate offline download: the rBrowser package itself
carries every first-party plugin.

## Which plugins are installed

rBrowser ships every first-party plugin in its package (`plugins\` beside `rbrowser.exe`), but
it installs only the ones you choose:

- **A fresh installation** asks in the [setup wizard](first-start#plugins): the
  recommended plugins are ticked, and you can untick any of them. Until the wizard answers, no
  optional plugin loads. Skipping the step or the whole setup installs the recommended set, and
  so does the next start when the wizard was closed without an answer. With the wizard switched off
  (`ui.firstRunWizard`), the first start installs the recommended set: the breakpoint analyser,
  the checks most people use (accessibility, error report, Lighthouse, SEO, visual regression),
  the console, network and storage panels, the overlays, rulers and guides, the colour picker,
  Peek, image overlay, the JSON/XML viewer, form autofill, the screenshot editor, recorder export
  and sitemap capture.
- **Your choice stays**: a plugin new in a later release of rBrowser is never installed by
  itself, and a plugin you removed does not come back. After the update that brings new plugins,
  the status bar names them once, with **Install all** (they load at once, no restart) and the
  catalog as the notice's setting; **Name new plugins after an update**
  (`plugins.catalog.newNotice`, on) switches the notice off. The setup wizard and
  **Settings › Plugins › Catalog** change the choice.
- `rbrowser --install-all-bundled-plugins` installs every plugin the package carries, for a team
  rollout or a test machine ([Command line](cli#options)).
- **Official catalog first, package as fallback.** A chosen plugin is installed from the official
  catalog when it offers a strictly newer version than the shipped one, signed by the same key
  and asking for no right the shipped one does not have; otherwise, and without a network, from
  the package. A newer copy that does not verify is listed as refused and the shipped version
  loads. Only a signed copy counts as first-party; an unsigned development copy is an ordinary
  plugin of yours. A catalog that did not answer is not asked again for five minutes.
  **Prefer the plugin catalog** (`plugins.catalog.preferRepository`, on) off installs every
  chosen plugin from the package and reaches no network.
- **Several versions in the package folder.** When `plugins\` holds more than one version of a
  plugin - a new ZIP unpacked over an older folder - the highest one loads, or the next older one
  when it is refused.
- **A project that needs a plugin.** When the project's `.rbrowser/config.json` has settings of a
  first-party plugin that is not installed (for example a `coverage` entry under `checks`), the
  status bar says *This project uses plugins that are not installed: ...* with an **Install**
  button that opens the catalog. **Name missing project plugins**
  (`plugins.catalog.missingNotice`, on) switches it off.

## The list of your plugins

> **Built for 0.8, not accepted on Windows yet.**

**Settings › Plugins › Installed plugins** (`⌘ , X`, `settings.open_plugins`) lists every plugin
rBrowser found - the bundled ones, the ones you installed and the project's - each with its
version, where it comes from (**Bundled**, **Installed**, **Project**), its signature (**Signed**,
**Signed by** a key, **Signed with an untrusted key**, **Unsigned**, **Signature invalid**) and
its state:

| State | What it means |
| --- | --- |
| **Active** | Loaded and running |
| **Disabled** | You switched it off; it loads again from the next start once switched on |
| **Paused** | Suspended after repeated failures; the row has a **Resume** button (see [below](#when-a-plugin-misbehaves)) |
| **Waiting for workspace trust** | A project plugin; it loads as soon as you [trust the project](workspace-trust) |
| **Not loaded** | The row says why |

Each row has a switch (**Load …**; it takes effect at the next start of rBrowser) and, where the
plugin has them, **Settings** and **Commands: n** links; **Commands: n** opens
[Keyboard Shortcuts](settings-window#settings--keyboard-shortcuts) filtered to that
plugin's commands. A package that was refused is named by its
file only - "Calls itself … (not verified)" - and has no switch: what an unverified package says
about itself is not taken as fact. While the plugins are still loading the list says so and
offers **Retry**; an empty list names the folder rBrowser looked in.

The page has three tabs: **Installed** (active, paused, waiting for workspace trust, or switched
on again for the next start), **Disabled** (switched off, failed to load or refused, with the
reason) and **Settings** (the plugin system's own keys, then one card per plugin under its name).
Installed and Disabled show their count once the list has loaded. A plugin you switch off moves
to Disabled at once, while its row still says that the next start decides. There is no separate
tab for failed plugins; **Retry** reads the list again, and a plugin that failed loads again at
the next start. With **Sections as tabs** (`settings.sectionTabs`) off, it is one page as before.

≡ › Plugins & extensions › list, install, enable, disable, remove and trust a key open this page.

**Show bundled plugins** (`plugins.showBundled`, on): off lists only the plugins you installed
and the project's; the bundled ones keep running.

AI agents read the same list with `plugins_list` (state, source, signature, error, commands and
settings per plugin; a refused package only by its file, state and error code). It also names
`missing` (plugins the project's config uses that are not installed) and `available` (shipped
plugins not chosen); MCP never installs a plugin.

## Catalog

**Settings › Plugins › Catalog** (`⌘ X B`, `plugins.catalog`) lists the plugins of the official
rBrowser catalog and of the plugin repositories you added. The list starts with the plugins that
ship with rBrowser (*Ships with rBrowser*), installed or not, each with one-click **Install** and
**Remove**; a change takes effect at once ([Live loading](#live-loading)). The official catalog lists every
first-party plugin with its group. Its signed index is published with each
stable rBrowser release; a beta release does not change it, so a beta's own plugins come from its
plugin release ([above](#where-plugins-come-from)), not from the catalog.

- **Find**: search by name, id, description or author; filter by kind (features, checks,
  analyzers, exporters) and show all plugins, the installed ones or the ones with an update.
- **Origins**: every row names its repository. When two repositories offer the same plugin, both
  rows are shown and only the one you choose is installed.
- **Install / Update** is two steps. **Install...** downloads the package and shows everything it
  may do - its full rights, the risky ones named, in the same view as the
  [workspace trust](workspace-trust) prompt - who signed it (author, key id, key
  fingerprint) and its release notes. Nothing is installed or trusted before you click
  **Install**. rBrowser checks the package's size and SHA-256 against the signed index, verifies
  its signature like a `.rbplugin` file and refuses it when it asks for anything you were not
  shown. The plugin loads at once. An update must be newer than the installed version;
  there are no downgrades.
- **Publisher keys**: a key you have not trusted yet needs a confirmation of its own, which says
  that trusting it lets every plugin it signs install and load without this question - not only
  this one. An update signed by another key than the installed version is a warning: a changed
  key can mean the plugin was taken over, and **Cancel** is the default.
- **Plugins that ship with rBrowser** get their updates from the official catalog: the newer
  version is the row's **Update**, reviewed like any catalog install. A package from another
  repository that uses the id of a shipped plugin but another signing key is refused. A plugin
  you copied into the plugin folder is never replaced by one from a catalog.
- **Update plugins automatically** (`plugins.catalog.autoUpdate`, off; only a person changes it,
  never an MCP client): on, the update check installs an update of a shipped or catalog plugin by
  itself when it is signed by the same key and asks for nothing more, and loads it at once (*n
  plugin updates were installed and loaded*); one that asks for more waits for your click.
- **Remove**: offered for the plugins that ship with rBrowser and for plugins installed from a
  catalog; a removed shipped plugin does not come back at a later start. Plugins you copied into
  the plugin folder are not removed here.
- **Check for updates**: the button fetches the signed indexes again. `⌘ X Q`
  (`plugins.check_updates`) checks from anywhere and says in the status bar how many updates
  there are. **Check for plugin updates at start** (`plugins.catalog.checkOnStart`, off) checks
  at every start; nothing is installed by itself. An update is offered only from the repository
  a plugin was installed from.
- **Your repositories**: **Plugin repositories** (`plugins.catalog.repositories`) takes, per
  repository, a name, the `https` address of its `rbrowser-plugin-index.json` and its Ed25519
  public key (base64). Plain `http` and addresses with a user name or password are refused, and
  a repository's address is never shown with credentials.
- **Security**: an index is refused when its signature does not hold, when it expired, when it is
  older than one already seen from the same repository, or when it breaks the index rules. A
  cached index is checked again at every start. AI agents over MCP can only read the catalog
  (`plugins_catalog_list`); they can neither install a plugin nor add a repository. Project
  plugins in `.rbrowser/plugins/` load only in a trusted workspace.

To publish your own repository, see
[Plugin development](plugin-development#publishing-a-plugin-repository).

## Live loading

Installing, updating or removing a plugin - from the catalog, the
[setup wizard](first-start#plugins) or the automatic update - and trusting a
project with plugins of its own take effect without a restart. The plugin's commands and
shortcuts, its entries in the palette and the menus, its panels, its scripts in the open views,
its checks, its settings and its MCP tools come and go at once; MCP clients are told that the
tool list changed. A plugin that did not change keeps running, and its page scripts stay in the
views. A call to a plugin that is removed while it runs ends with an error
(`plugins.error.not_available`), never with a crash. Only when no load can run - rBrowser is
closing - does the catalog say that the change applies at the next start.

The **Load …** switch in the list of your plugins takes effect at the next start.

## Progress in the activity bar

A plugin call that reports how far it is - the [width sweep](checks#width-sweep) reports
each width - has an entry **Plugin progress** in the [activity bar](toolbar#activity-bar):
the plugin's name and "40 of 160", or "working" when it names no total. Several plugins at once
share the entry, the first named and the others counted. **Cancel** runs the plugin's own cancel
command where its manifest has one (`plugin.width_sweep.cancel` for the sweep). The entry is
updated at most four times a second per plugin and goes when the plugin's last running call ends -
answered, failed, timed out or cancelled. **Plugin progress in the activity bar**
(`ui.activityBar.show.plugins`, on) switches the entry off; the progress then shows only as its
indicator in the toolbar.

## What a plugin may do

Plugins run in a sandbox (WebAssembly) and get only the rights their manifest names, for example
reading the views, running a script in a view, fetching URLs at a limited rate, reading
`.rbrowser/`, writing to `.rbrowser/out/<plugin>/`, or reporting findings. **Settings › Plugins**
shows each plugin's rights, version and health, and switches it on or off.

**First-party ids are rBrowser's.** A plugin with the id of one of rBrowser's own plugins
(`api-client`, `load-test`, `form-autofill`, ...) loads from your plugin folder or a project, and
installs from the catalogue, only when rBrowser's release key signed it; otherwise it is refused
with `plugins.error.first_party_id`. Only a first-party plugin's panel acts for you in the API
client and the load test; another plugin's panel has an MCP client's rights there. A panel cannot
open network connections, WebRTC included, and navigates only to its own files.

**Page scripts** a plugin injects into every view count as a right of their own: the trust dialog
and the catalogue's review show them marked **Risky**, and an update that adds them is never
installed by itself.

**Reading `.rbrowser/`** never reaches `config.local.json` or the login states in
`.rbrowser/out/state/`. Of `.rbrowser/out/` a plugin reads its own folder; another plugin's output
only when its manifest names it with a glob that starts with `.rbrowser/out/`.

**The consent probe** (the right `consent-probe`, used by the [consent check](consent-check))
has rBrowser load a page in a fresh, temporary session of its own and report its requests,
cookie names and storage keys - never a view's session, never a cookie value. It loads only
public addresses and the trusted project's own sites; anything else is refused with
`plugins.error.probe_url_denied`. **Consent probe on any address**
(`plugins.consentProbeAnyUrl`, Settings › Plugins, off) lifts the limit; like the Lighthouse
switch below it is protected, a person's switch only.

**Lighthouse from a plugin** runs only on an address of a site the views show (the same scheme,
host and port); any other address is refused with `plugins.error.sidecar_url_denied`.
**Lighthouse on any address** (`plugins.lighthouseAnyUrl`, Settings › Plugins, off) lifts the
limit. It is protected: only a person switches it in the settings window, never an MCP client.

A plugin's settings appear in the matching category (the SEO plugin under **Checks › SEO**) and
on the plugin's own page under **Plugins**. A check plugin can list commands for the
[page's context menu](grid-and-views#the-pages-context-menu) (**Checks ›**), where they
run for the view you right-clicked.

## Built-in plugins

| Plugin | What it does | Version |
| --- | --- | --- |
| Breakpoint analyser | Proposes breakpoints from your CSS and project files | 0.1, 0.3 |
| Recorder export | Turns a recording into a flow or a Playwright test | 0.5 |
| Visual regression | Compares views with baselines | 0.5 |
| Sitemap capture | Screenshots every sitemap page in every breakpoint | 0.5 |
| [Console](devtools-panels#console) | One console for all views | 0.6 |
| [Overlays](overlays) | Overflow detector, highlights, outlines, [tab order](overlays#tab-order) and more | 0.6, 0.7 |
| [Peek](inspecting) | Inspector on Alt+hover | 0.6 |
| [Rulers and guides](overlays#rulers-and-guides) | Rulers, guides, grid overlay | 0.6 |
| [Accessibility (axe)](checks#accessibility-axe) | Accessibility check | 0.6 |
| [Lighthouse](checks#lighthouse) | Lighthouse report (Chromium) | 0.6 |
| [SEO](seo) | Meta, canonical, alt texts, hreflang, parity; search result and social previews | 0.6, 0.8, 0.9 |
| [Storage](devtools-panels#storage), [Network](network-panel), [Outline](devtools-panels#outline) | Panels across all views; mocks and HAR; the outline's differences between the breakpoints and reading order | 0.7, 0.9.4 (built) |
| [Snippets](devtools-panels#snippets), [JSON/XML viewer](inspecting) | Tools | 0.7 |
| [Simulators](simulators) | Colour vision deficiencies, vision impairments, sunlight, a dimmed screen | 0.7 (built) |
| [Image overlay](image-overlay) | The design image over the page, per breakpoint | 0.7 (built) |
| [Colour picker](color-picker) | Pipette on rendered pixels, contrast, palette, characters per line | 0.7 (built) |
| [Form autofill](form-autofill) | Valid or invalid test data in every form, never submitted | 0.7 (built) |
| [Fonts](fonts) | Fonts of every view, rendered vs declared, font check | 0.7 (built) |
| [Todo](todo) | The project's `.todo` files (Todo+ format) as checklists; changes only in a trusted workspace | 1.1 (built) |
| [Screenshot editor](screenshot-editor) | Annotate, redact and crop screenshots | 0.8 (built) |
| [Coverage](checks#coverage) | Unused CSS and JS per breakpoint | 0.8 (built) |
| [PWA check](checks#pwa-check) | Manifest, icons, service worker, installability | 0.8 (built) |
| [Error report](checks#error-report) | JS errors, 404/5xx, mixed content, CSP, deprecations per view | 0.8 (built) |
| [Framework DevTools](devtools-panels#vue-and-react-devtools) | Vue and React DevTools as panels for the active view, offered when a page runs the framework | 0.8 (built) |
| [HTML validation](checks#html-validation) | The page source or the rendered DOM validated like the W3C validator: html-validate offline, or a Nu HTML Checker you set; project rules | 0.9, 0.9.4 (built) |
| [Structured data](structured-data) | The page's schema.org data (JSON-LD, Microdata, RDFa) as a tree, checked against the vocabulary and the rich results' needs | 0.9 (built) |
| [Width sweep](checks#width-sweep) | One view driven through a range of widths; layout breaks between the breakpoints as width ranges | 0.9.3 (built) |
| [Responsive images](responsive-images) | The file each view took from `srcset` or `<picture>`, too large or too small for its pixel density, `sizes` and the LCP image | 0.9.3 (built) |
| [Security headers](security-headers) | Security headers and cookie flags of the page, compared across the environments | 0.9.3 (built) |
| [Container queries](container-queries) | Size containers framed in every view, their `@container` conditions and bounds, a container's width dragged | 0.9.4 (built) |
| [Consent check](consent-check) | Requests to other sites, cookies and storage keys before consent and after "Reject all" | 0.9.4 (built) |
| [Live CSS](live-css) | A CSS draft applied in every view at once, block by block in all views or chosen breakpoints, copied as media queries | 0.9.4 (built) |

## When a plugin misbehaves

A plugin that hangs or uses too much memory is stopped after its time or memory limit; rBrowser
and the other plugins carry on. After three failures within five minutes
(**Settings › Plugins › Crash limit**, `plugins.crashLimit`) the plugin is paused until you
resume it. A request from a plugin's page script that gets no answer within 30 seconds counts as
such a failure.

Each plugin is paused on its own: one plugin's failures never pause another, and a long call of
one plugin - a Lighthouse run - does not hold up the others.

To resume, click **Resume** on the paused plugin's row in **Settings › Plugins › Installed
plugins**, or run **Resume a paused plugin** (`⌘ X U`, `plugins.resume`, also in the command
palette): it resumes every paused plugin and names them in a notice, or says that no plugin is
paused.

What a plugin's page script logs never reaches the page's console, where it would pass for the
page's own; it goes to the rBrowser log, and to the [shared console](devtools-panels#console)
only with **rBrowser's own messages** (`console.showRbrowserMessages`). A plugin may post short
notices to the status bar under its name - the colour picker names the colour it took - at most
one a second, and only with the right `status`.

**Panel message limit.** A plugin panel and rBrowser exchange messages of at most
`plugins.panelMessageMaxBytes` bytes of JSON, in either direction: a call, its answer and an
event. The default is 4 MiB; **Panel message limit** (Settings › Plugins, under *Installed
plugins*) takes 64 KiB to 16 MiB. A message over it is refused, and the panel says so in one sentence that names the
setting. The scripts plugins run in the pages of the views keep their own 64 KiB per message:
that data comes from the pages. Panels that ask for an answer of a given size (SEO, Outline,
Fonts, PWA check) use the limit.

**Page-script messages to panels.** A page decides how often a plugin's page script sends, so
rBrowser lets each plugin's page script in each view send at most 1024 messages to its panels at
once and 512 a second after that - the same fixed limits for every plugin, with no setting. What
is over is dropped, counted in the [timing counters](about#timing-counters)
(`plugin.emitDropped`) and logged at most once a minute per plugin, with the number dropped since
the last line.

## Writing a plugin

See [Plugin development](plugin-development): the SDK's MIT-licensed templates for feature, check,
analyser and export plugins, the manifest, the rights and how to sign a package.
