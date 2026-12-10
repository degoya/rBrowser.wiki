# Plugin development

A plugin is a **signed WebAssembly component** with a manifest. It runs in a sandbox with no file
system, no processes and no network of its own, and reaches only the host functions its
manifest's **capabilities** grant. Rust is the language of the templates.

## Start from a template

The SDK lives in `sdk/` of the rBrowser repository and is licensed **MIT** (templates, WIT
contract, CI workflow), so your plugin can carry any licence.

| Template | Kind | What it does |
| --- | --- | --- |
| `sdk/templates/feature` | `feature-plugin` | Commands, MCP tools (`<mcp_prefix>_<tool>`), panels, page scripts |
| `sdk/templates/check` | `check-plugin` | Findings in the shared format |
| `sdk/templates/analyzer` | `analyzer-plugin` | Proposes config changes a person applies |
| `sdk/templates/export` | `export-plugin` | Turns a recording into code |

Copy a template folder, rename the package in `Cargo.toml` and the `id`, `key_id` and texts in
`manifest.toml` and `locales/en.json`, then change the logic in `src/lib.rs`.

```bash
cargo test                                            # the logic, natively - no WASM needed
cargo build --release --target wasm32-unknown-unknown
wasm-tools component new target/wasm32-unknown-unknown/release/<crate>.wasm -o target/component.wasm
rb-plugin-pack package . --component target/component.wasm --key <private.pem> --out target/my.rbplugin
rb-plugin-pack conformance target/my.rbplugin --trust <key_id>=<public key>
```

`rb-plugin-pack` is built from the rBrowser repository
(`cargo run -p rb-plugin-host --bin rb-plugin-pack -- <command>`); `sdk/ci/plugin.yml` runs all
of the above in a CI job.

## The manifest

`manifest.toml` names the plugin and everything it adds:

- `id` (lower-case words joined by `-`), `version` (SemVer), `api_version` (`0.1.0`), `kinds`;
- `mcp_prefix`: your MCP tools are `<prefix>_<tool>`. A prefix another plugin holds, or one of
  rBrowser's own areas (`settings`, `views`, `plugins`, ...), refuses the plugin with the reason;
- `[capabilities]`: the rights, see below;
- `[locales]`: `en` is required; every key lies below `plugin.<id>.`;
- `[settings]`: a JSON schema whose keys hang into an **existing** settings category (a new
  top-level category refuses the package); the annotations are [below](#settings-annotations);
- `[[commands]]`, `[[tools]]`, `[[page_scripts]]`, `[[panels]]`, `[[cli]]`; a panel's `icon`
  names its side bar icon, a [Lucide](https://lucide.dev/icons) name (`[a-z0-9-]`, 1 to 40
  characters, never a URL or a path). rBrowser draws only the icons it bundles, offline: any other
  name, or none, shows a puzzle piece;
- `context_menu`: ids of your `[[commands]]` the page's context menu offers under **Checks**, in
  this order, each run for the view the person right-clicked. Optional; existing commands only,
  no menu callbacks of your own;
- `follows_url = true` (a `check-plugin` only): your check checks the page `checks_run`'s `url`
  names itself, reading `$askedUrl` from its context's `args`. Without it, rBrowser skips your
  check with the reason `url` for every view that shows another page than the one asked for, and
  never calls it there - declare it only when your check loads that page on its own.

Every command has a default key, usually below `⌘ X`, and either an MCP tool or a reason why it
has none. A default that is reserved or taken stays unbound; the command remains reachable
through the leader. See [Keyboard shortcuts](shortcuts).

## Settings annotations

Every key of your `[settings]` schema carries `x-category`, `x-section` and `x-order`, which put
it into the settings window; `scripts/check-settings.sh` refuses a key without them. The window
then builds the field from the schema, with these further annotations:

| Annotation | On | What it does |
| --- | --- | --- |
| `x-input` | a string that is a path | `"file"` or `"folder"`: the native dialog behind the **Browse...** button. Required on a string key whose last segment ends in `path` or `dir` (`network-panel.mocksDir`), inside a list's items too |
| `x-options` | a free string, or a list of strings | Values suggested while typing; the value stays free text. A closed set is an `enum` instead, and a list with `enum` items becomes checkboxes |
| `x-help-key` | any key | The i18n key of the help text; default `plugin.<id>.settings.<key>.help` |

The help text is required for every key: what the setting is for, its effect, an example. The
window shows it at the help icon with the default from the schema, the search finds it, and
`settings_get` answers it as `help`. Label and description keep their keys
`plugin.<id>.settings.<key>.label` and `.description`.

Your plugin reads the effective value of its own key with `settings.get(key)`, as JSON text.
`settings.get("checks.rules")` answers the levels the person set on your own rules: an object of
rule id (without your plugin's prefix) to `off`, `info`, `warning` or `error`, the project's keys
over the user's. It is read only, and another plugin's rules never show; use it to show your
findings at the severity the findings run gives them. `settings.get("plugins.active.<id>")`
answers `true` while the first-party plugin `<id>` is active - installed, loaded and not
switched off - and `false` for anything else, a plugin a person installed included; rBrowser's
own checks use it to leave a finding to the plugin that is its source.

## Capabilities

| Capability | Grants |
| --- | --- |
| `views` | Read the views (id, breakpoint, size, URL, title) |
| `evaluate` | Run a script in a view (isolated world) |
| `cdp` | CDP commands of the listed domains (`Browser`, `Target`, `Storage` and a few others never); `cdp = { domains = ["Page"], window_image = true }` also reads a view's window image without a clip (the colour picker's right); `Page.captureScreenshot` at most ten a second |
| `http` | Fetch `http`/`https` URLs, rate-limited (default 4 per second). Of your own headers only `accept` and `accept-language` go out. The one header the host adds itself is the Basic auth credential a person stored for an environment, only to that environment's exact origin (scheme, host, port; `https`, or `http` only to a loopback address) and never to a redirect target - your plugin never sees it. The answer carries `www-authenticate` and `proxy-authenticate`, so a `401` or `407` can be reported as a page asking for a sign-in instead of being judged as the page |
| `project-read` | Read `.rbrowser/` and the declared globs - never `config.local.json` |
| `out-write` | Write below `.rbrowser/out/<plugin-id>/` only |
| `findings` | Report findings |
| `sidecar` | Call the Node sidecar |
| `status` | Post short notices to the status bar (`"status"` posts): your own texts, shown as `<plugin>: <text>`, cleaned of control characters, at most 200 characters and one a second; a command whose notice showed gets no generic `<command>: done` |

A component that imports more than its manifest grants is refused when it is installed. A call
without the right fails with `plugins.error.capability_denied`.

### Files larger than one call

`project.read` and `out.write` move at most 8 MiB a call. For larger files - a long full-page
screenshot, say - two optional interfaces come with the same rights:

| Interface | Capability | What it does |
| --- | --- | --- |
| `project-range.read(path, offset, length)` | `project-read` | Reads at most `length` bytes (8 MiB a call at most) of `path` from `offset`, and answers the file's whole length; fewer bytes at its end, none past it. The path is checked as `project.read` checks it. |
| `out-stream.begin(path)`, `append(bytes)`, `commit()` | `out-write` | Writes a file in parts: `begin` takes `out.write`'s path and opens a hidden file beside it, `append` adds at most 8 MiB a call (the file at most 2 GiB), `commit` renames it over `path` at once - a reader sees the old file or the whole new one, never a part. |

One stream is open at a time per plugin call. A second `begin`, a failed `append` or `commit` and
the end of the call (returned, failed or stopped by the time limit) drop the uncommitted file, so
nothing of it stays on disk. A component that imports neither interface needs nothing of them.

## Panels and page scripts

A panel runs in a sandboxed frame with no network, so a few things work differently from a web
page:

- **No `<form>`.** The sandbox blocks a form's submission before its `submit` event: make Apply a
  `type="button"` and let Enter in a field call it - or apply every change at once.
- **No storage.** `localStorage` and `sessionStorage` throw when read; a library that reads them
  while it loads needs an in-memory stand-in first.
- **No page zoom.** Ctrl + wheel and Ctrl + Plus, Minus and 0 never zoom a panel: the panel
  runtime takes them away from Chromium, which would zoom every window of rBrowser's interface
  with it. Your panel still gets the wheel event (with `defaultPrevented` set) and can turn it
  into a zoom of its own, as the screenshot editor does around the pointer. A panel without the
  runtime is set back to no zoom by rBrowser and flickers for that moment, so take the gestures
  in the page.
- **The shared look: Nuxt UI.** Every first-party panel is a Vue 3 app on
  [Nuxt UI](https://ui.nuxt.com) (the Vue plugin, Tailwind compiled, Lucide icons bundled - no web
  fonts, no icon fetches), built from `plugins/<id>/web/src/panel/` with the shared source package
  `plugins/web-common/panel-ui/`; your plugin's panel can use the same parts
  ([below](#nuxt-ui-panels-for-your-plugin)). Use a Nuxt UI component wherever one fits, and build
  your own only from Nuxt UI parts.
  - **One build per panel**: `web/vite.config.ts` is
    `panelConfig({ id, root, license, source })` of `panel-ui/vite.panel.ts` and writes
    `panel/dist/` - `panel.js` (one IIFE, no `type="module"`), `panel.css` (only the classes you
    use) and `THIRD-PARTY-LICENSES.txt`; `license` and `source` go into the header of the built
    files. `panel/index.html` loads `dist/panel.css` and, after `<div id="app">`, `dist/panel.js`.
    **Your panel bundles everything** - Vue, the Nuxt UI components it uses, panel-ui and the
    styles - so it runs on any rBrowser version.
  - **rBrowser's own panels share a runtime.** The app serves Vue, the Nuxt UI components its
    panels use, panel-ui and their styles once, at `rbrowser://plugin/_runtime/1/`, under the
    panels' unchanged sandbox and CSP; a first-party panel is built with `runtime: true` and
    carries only its own code and rules (held to 192 KiB of script and 16 KiB of styles). The
    runtime's module list follows every Nuxt UI release and is no contract for other plugins, so
    the SDK template leaves `runtime` off.
  - `web/src/panel/main.ts` calls `mountPanel(App, { prefix: 'plugin.<id>.', name })`. Its
    prelude puts an in-memory stand-in where the sandbox refuses `localStorage`, follows the
    app's theme (`ui.theme`) and connects to the panels window. A component gets `usePanel()`:
    `t(key, params)` with ICU plurals, `error(failure)` - one sentence, the code's text and its
    reason, never the code -, `call({ tool } | { command }, args)`, `post(message)`, `strings`,
    `settings`, `ready` and `waiting` (true while the host says your plugin is busy with another
    call, such as a check run).
  - **Events.** A page script's `emit`, an answer's `$post` to the panel and the host's own
    events reach a component through `onPanelEvent((message, view) => ...)` of
    `panel-ui/src/events.ts`; it returns the function that stops listening, and `view` is set
    when the host names one. A panel that needs no events bundles none. A page script's `emit`
    is held to 1024 messages at once and 512 a second per view, for every plugin alike; what is
    over is dropped, counted (`plugin.emitDropped`) and logged once a minute - send a summary
    per frame rather than one message per page event.
  - `App.vue` starts with `PanelFrame` (title, icon, the header's actions as `IconAction`s, the
    status line), then Nuxt UI components. Code in [syntax colours](devtools-panels#syntax-colours)
    comes from `panel-ui/src/code/` (`CodeBlock`, `CodeEditor`). Tabs go in `PanelTabs` of
    panel-ui, a drop-in for `UTabs` with the same attributes, `v-model` and slots: one row that
    scrolls sideways with back and forward buttons, never a scroll bar. Tests run in Vitest with
    `mountPanel`; `npm run test:e2e` in `panel-ui` loads the panels in headless Chromium inside the
    real sandbox and fails on any request or console message - a panel joins it with a spec in
    `panel-ui/scripts/e2e-panels/<plugin>.mjs`.
  - **The worked example** is `plugins/hello-panel` (a test plugin, never shipped): a header
    action that calls a tool, the answer in the status line, the page scripts' events in a table,
    a failed call as one sentence.
  - **One exception:** the [Vue and React DevTools](devtools-panels#vue-and-react-devtools)
    (`framework-devtools`) keep their own look. The React panel is the React DevTools frontend
    itself, drawn by its own React - Nuxt UI, a Vue library, cannot draw it - and the Vue panel
    follows Vue DevTools' component tree, so both read as the tools a React or Vue developer
    knows.
- **Shared files without copies.** A panel of classic scripts lists the files of
  `plugins/web-common/panel/` it loads (`texts.js`, the highlighters) in
  `plugins/<id>/web-common.txt`, one per line; packing the plugin copies them into its `panel/`.
  A panel built with a bundler imports them instead.
- **The app's theme.** The `settings` message carries `ui.theme` (`system`, `light`, `dark`)
  beside your own keys, and again when it changes; a Nuxt UI panel follows it by itself.
- **Texts and errors.** A count is an ICU plural (`{n, plural, one {# view} other {# views}}`),
  never `{n} views`, and no text sets an error `{code}` in; the i18n lint holds every catalogue to
  both. A failed call is shown as a sentence with its reason. The panels window waits up to ten
  minutes for a call and logs every failure with its code and reason.
- **Opening a link.** A panel opens a web page by posting
  `{ target: 'host', action: 'open_link', url, id? }` - only within the click of the person
  (the panels window checks the user gesture), at most one link per plugin and second, and only
  `http` and `https` addresses. It opens where **Open links in** (`ui.openLinksIn`) says. With an
  `id` the host answers `{ type: 'result', id, ok: true, value: { opened } }`, or
  `{ type: 'result', id, ok: false, error }` with `error` one of `links.error.scheme` (not
  `http`/`https`), `links.error.invalid` (no valid web address), `links.error.gesture` (no click)
  or `links.error.busy` (too soon after the last link).
- **Kept while hidden.** A panel that posts `{ "type": "keep" }` to the panels window has its
  frame kept alive, hidden, while another panel is shown, until the panel leaves the list. It
  grants nothing else. Use it for a panel that is slow to fill, so switching back to it is
  instant; the [Todo panel](todo) sends it when it starts.

A page script logs with `rbPlugin.log(level, ...values)` or its own `console`: the lines go to
the rBrowser log and, with `console.showRbrowserMessages`, the shared console as `rBrowser: <plugin>` - never into the page's console, where they would pass for the page's. A script that
throws reports its stack. A request (`rbPlugin.send`) that gets no answer within 30 s fails with
`plugins.error.no_answer`; the host gives it up too and counts it as the plugin's failure, so a
plugin that hangs is suspended. Keep one request in flight per view and ask nothing while there
is nothing to show.

**Page scripts only while needed.** By default your page scripts run in every document of every
view. A plugin that draws only now and then - an overlay, a draft - can keep them out while
nothing of it is shown: any answer of its component that is a JSON object (`@page` included) may
carry `"$pages": true` or `"$pages": false`, which the host takes out of the answer like `$post`.

- `false` removes the scripts from every view as switching the plugin off would: `onStop` runs in
  the documents that have them, new documents get none, and the posts to the pages in that same
  answer are dropped.
- A post to the pages (`"all"` or a view), a change of the plugin's settings, or `true` brings
  them back into every view, the current documents included. The posts that woke the plugin
  reach each view's script on its first call to the host (a request, an event or a log line), so
  a script should ask its component for the state when it starts.
- The answer is for all views at once: say `false` only when no view shows anything of your
  plugin.

The first-party overlay plugins answer it in their page script's start request: overlays,
container queries, simulators, image overlay, rulers and guides, and Live CSS. The colour picker
does too: its start request and every answer that ends the last thing a view shows of it - a
pipette, an element choice, long lines or the palette's marks - say `false`. A component lives
for one call, so it keeps what is shown in a file of its own under `.rbrowser/out/` (the colour
picker's `pages.json`) and says `true` whenever it cannot read it.

### Overlays: one host, `rbPlugin.layers`

Everything a page script draws over the page goes into the page's one `<rbrowser-layers>`
element at the end of `<html>`, so DevTools' Elements panel shows one collapsed line for all of
rBrowser's overlays (see [DevTools](devtools#rbrowsers-own-elements-and-contexts)). Draw in
a host element of your own with a closed shadow root and hand it to `rbPlugin.layers`:

```js
const host = document.createElement(`rbrowser-${rbPlugin.id}`);
const root = host.attachShadow({ mode: 'closed' });
// ... draw into root ...
rbPlugin.layers.add(host);          // instead of document.documentElement.append(host)
rbPlugin.onStop(() => rbPlugin.layers.remove(host));
```

- `rbPlugin.layers.add(host)` finds or makes the container, puts the host into it and marks it
  `data-rbrowser-plugin="<your id>"`; it answers false while the document has no root element
  and after `onStop`. Call it again when your host is no longer `isConnected` (the page replaced
  `<html>` or removed the container) - the container is made anew.
- `rbPlugin.layers.remove(host)` takes the host out; the container goes with its last layer.
- Style your host as before: `position: fixed` stays on the viewport, `position: absolute` at
  `0,0` scrolls with the page - the container adds no box, stacking context or containing block.
- Give the host `pointer-events: none` and only a real handle `auto`. The sync agent passes over
  every event inside an `rbrowser-*` element, and "Inspect element" over every `rbrowser-*`
  element and every one marked `data-rbrowser-plugin`, so the page's element under your layer is
  the one inspected.
- Bundled page scripts and code your component runs through `evaluate` (no `rbPlugin` there)
  import the same logic from `plugins/web-common/src/layers.ts` (`addLayer(host, id)`,
  `removeLayer(host)`).

## Nuxt UI panels for your plugin

A panel of your own looks like rBrowser's when it uses the same parts. The SDK's feature template
(`sdk/templates/feature`) has a Nuxt UI panel in `web/` that calls the template's `count_views`
tool: a status line ("The grid has 2 views."), a badge per width, an empty state without views
and **Refresh**. It builds with **panel-ui**, the runtime of rBrowser's own panels, which the
template carries as a copy in `web/web-common/` (`panel-ui/` and `panel/texts.js`), so the same
relative paths hold.

| | |
| --- | --- |
| Version | panel-ui 0.1.0 with Vue 3.5.47, Nuxt UI 4.13.1, Tailwind CSS 4.3.5 and the Lucide icons (`@iconify-json/lucide` 1.2.165), built with Vite 8.4.2 on Node 26.15.0; `web/package.json` pins them |
| Licence | panel-ui and `texts.js` are **MIT**, like the SDK. What the build bundles is MIT (Vue, Nuxt UI and its packages, Tailwind CSS) and ISC (Lucide); the build writes every package's name, version and licence text into `panel/dist/THIRD-PARTY-LICENSES.txt` - ship it with the panel |
| How to include it | Keep `web/web-common/` as it is - replace it with a newer SDK's copy, never edit it. It also carries the build presets rBrowser's own plugins use: `web/tsconfig.json` extends `web-common/tsconfig.base.json`, and `web/vitest.config.ts` is `panelTestConfig()` of `web-common/panel-ui/vitest.panel.ts`. Name your plugin in `web/vite.config.ts` (`id`, `license`) and in `web/src/panel/main.ts` (the text prefix `plugin.<id>.`) |
| Size | The example: `panel.js` about 350 KB (110 KB gzip), `panel.css` 206 KB (26 KB gzip), everything bundled; panel-ui's budget for a panel that bundles everything is 672 KiB of script and 256 KiB of styles (`BUDGET` in `panel-ui/vite.panel.ts`) |

Build the panel before you pack the plugin; the template does not check in `panel/dist/`:

```bash
cd web
npm ci && npm run build && npm test     # writes ../panel/dist (panel.js, panel.css, THIRD-PARTY-LICENSES.txt)
cd ..
rb-plugin-pack package . --component target/component.wasm --key <private.pem> --out target/my.rbplugin
```

The manifest names the panel with `[[panels]]` (`entry = "panel/index.html"`, `icon`), and
`sdk/ci/plugin.yml` builds and tests the panel on Node 26.13.1 with the rest. The panel runs in the
sandbox described [above](#panels-and-page-scripts): no network, no web fonts, no icon downloads,
no `localStorage`.

## Limits

Each call runs in a fresh sandbox with a time limit (10 s by default), an instruction budget and
a memory limit (64 MiB by default), all adjustable in `[limits]` up to fixed ceilings:

| Key | Default | Ceiling |
| --- | --- | --- |
| `timeout_milliseconds` | 10000 (10 s) | 30 minutes |
| `fuel` (instructions) | 2000000000 | 100 times the default (200000000000) |
| `memory_bytes` | 64 MiB | 512 MiB |

A manifest asking for more is refused. A plugin that fails repeatedly is suspended; rBrowser and
other plugins are never affected.

## Signing and trust

- `rb-plugin-pack keygen --out <folder outside your repository>` makes an Ed25519 key pair. Keep
  the private half in your secret store.
- The signature covers every file of the package; a changed file refuses it
  (`plugins.error.signature_invalid`).
- The first time someone installs a plugin signed with your key, rBrowser shows the key's
  fingerprint for them to confirm.
- **Development mode** (**Settings › Plugins**, `plugins.developmentMode`) loads unsigned
  packages, marked as such.
- Plugins in a project's `.rbrowser/plugins/` load only once the project is trusted.

## Publishing a plugin repository

People install your plugins from **Settings › Plugins › Catalog** once they add your repository
([Catalog](plugins#catalog)):

1. Make a repository key once: `rb-plugin-pack keygen --out <folder outside the repository>`;
   store the PEM as the secret `REPOSITORY_SIGNING_KEY` and give people the printed public key.
2. Sign your plugin on every version tag: `sdk/ci/plugin.yml` (secret `PLUGIN_SIGNING_KEY`)
   attaches `<id>-<version>.rbplugin` to the tag's GitHub release.
3. Copy `sdk/ci/repository.yml` to `.github/workflows/`, set `KEY_ID` and `TRUSTED_KEYS` (your
   plugin key id and public key) and switch GitHub Pages to "GitHub Actions". The workflow lists
   every signed package, signs `rbrowser-plugin-index.json` and publishes both; it signs again
   once a month, because an index expires (`VALID_DAYS`, at most 366).
4. People add `https://<owner>.github.io/<repository>/rbrowser-plugin-index.json` with your
   public key in **Settings › Plugins › Catalog**.

By hand: `rb-plugin-pack index <folder> --out rbrowser-plugin-index.json --key <pem>
--key-id <id> --sequence <n> [--base-url <https://...>] [--validity-days <n>]
[--trust <key_id>=<base64>]...`. The sequence must rise with every index (the workflows use the
Unix time).

A package that uses the id of a plugin shipping with rBrowser but another signing key is
refused; such a plugin is updated only from the official catalog. An update must carry a higher
version, and one signed with another key asks the person to confirm the new key first.

The official catalog works the same way: the first-party plugins are published per release as
`plugins-vX.Y.Z` on GitHub, and the catalog's index is
`https://github.com/degoya/rBrowser/releases/download/plugin-index/rbrowser-plugin-index.json`,
which only a stable release replaces.

## Texts

Every visible string is a key below `plugin.<id>.` in `locales/en.json`, in the same format as
rBrowser's own ([Translations](i18n)).
