# Plugins

Most of rBrowser's features beyond the grid and sync are plugins — the same kind of plugin you can
write yourself. A plugin can add commands with shortcuts, MCP tools, settings, panels, overlays
and checks.

## Where plugins come from

| Source | How | Trust |
| --- | --- | --- |
| **Built in** | Ship with rBrowser, installed on first start | Signed by rBrowser |
| **Installed by you** | **Settings › Plugins › Install** with a `.rbplugin` file | Signed; a new signing key is shown with its fingerprint for you to confirm |
| **From the project** | Checked into `.rbrowser/plugins/` by your team | Loaded only after you trust the project; the trust prompt lists what each plugin may do |

An AI agent cannot install or trust a plugin.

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
| **Paused** | Suspended after repeated failures (see [below](#when-a-plugin-misbehaves)) |
| **Waiting for workspace trust** | A project plugin; it loads after you [trust the project](workspace-trust) |
| **Not loaded** | The row says why |

Each row has a switch (**Load …**; it takes effect at the next start of rBrowser) and, where the
plugin has them, **Settings** and **Commands** links. A package that was refused is named by its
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

**Show bundled plugins** (`plugins.showBundled`, on): off lists only the plugins you installed
and the project's; the bundled ones keep running.

AI agents read the same list with `plugins_list` (state, source, signature, error, commands and
settings per plugin; a refused package only by its file, state and error code).

## What a plugin may do

Plugins run in a sandbox (WebAssembly) and get only the rights their manifest names, for example
reading the views, running a script in a view, fetching URLs at a limited rate, reading
`.rbrowser/`, writing to `.rbrowser/out/<plugin>/`, or reporting findings. **Settings › Plugins**
shows each plugin's rights, version and health, and switches it on or off.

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
| [SEO](seo) | Meta, canonical, alt texts, hreflang, parity; social previews later | 0.6, 0.8 |
| [Storage](devtools-panels#storage), [Network](network-panel), [Outline](devtools-panels#outline) | Panels across all views; mocks and HAR | 0.7 |
| [Snippets](devtools-panels#snippets), [JSON/XML viewer](inspecting) | Tools | 0.7 |
| [Simulators](simulators) | Colour vision deficiencies, vision impairments, sunlight, a dimmed screen | 0.7 (built) |
| [Image overlay](image-overlay) | The design image over the page, per breakpoint | 0.7 (built) |
| [Colour picker](color-picker) | Pipette on rendered pixels, contrast, palette, characters per line | 0.7 (built) |
| [Form autofill](form-autofill) | Valid or invalid test data in every form, never submitted | 0.7 (built) |
| [Fonts](fonts) | Fonts of every view, rendered vs declared, font check | 0.7 (built) |
| [Screenshot editor](screenshot-editor) | Annotate, redact and crop screenshots | 0.8 (built) |
| [Coverage](checks#coverage) | Unused CSS and JS per breakpoint | 0.8 (built) |
| [PWA check](checks#pwa-check) | Manifest, icons, service worker, installability | 0.8 (built) |
| [Error report](checks#error-report) | JS errors, 404/5xx, mixed content, CSP, deprecations per view | 0.8 (built) |
| [Framework DevTools](devtools-panels#vue-and-react-devtools) | Vue and React DevTools as panels for the active view, offered when a page runs the framework | 0.8 (built) |

## When a plugin misbehaves

A plugin that hangs or uses too much memory is stopped after its time or memory limit; rBrowser
and the other plugins carry on. After three failures within five minutes
(**Settings › Plugins › Crash limit**) the plugin is suspended until you resume it (`⌘ X U`).
A request from a plugin's page script that gets no answer within 30 seconds counts as such a
failure.

What a plugin's page script logs never reaches the page's console, where it would pass for the
page's own; it goes to the rBrowser log, and to the [shared console](devtools-panels#console)
only with **rBrowser's own messages** (`console.showRbrowserMessages`). A plugin may post short
notices to the status bar under its name - the colour picker names the colour it took - at most
one a second, and only with the right `status`.

## Writing a plugin

See [Plugin development](plugin-development): the SDK's MIT-licensed templates for feature, check,
analyser and export plugins, the manifest, the rights and how to sign a package.
