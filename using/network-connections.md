# Network connections

rBrowser has **no telemetry**: it sends no usage data, no logs and no crash dumps anywhere, and it
has no account and no server of its own. Crash dumps stay in rBrowser's local data folder (the
crash reporter has no upload address), and a [diagnostics ZIP](faq#reporting-a-bug) leaves your
computer only when you attach it to something yourself.

This page lists every connection **rBrowser itself** makes, when it makes it, what goes out and the
setting that switches it off. The pages you open in the views make their own requests, as in any
browser - and so do the Chrome extensions you load and the plugins you allow to fetch URLs.

`⌘` is the leader `Ctrl+Shift+Space`. Every download below goes over `https` only and is checked
against a SHA-256 or a signature before it is used. rBrowser's own requests send the user agent
`rBrowser/<version>`; the WebKit download goes through the bundled Node.

## By default

The update check and the plugin catalog can connect without a command of yours. Both go to
GitHub and carry nothing about you, your projects or your settings - only what every web request
carries: your IP address and the user agent.

| Connection | Endpoint | When | Switch |
| --- | --- | --- | --- |
| **Update check** | `github.com/degoya/rBrowser/releases/latest/download/rbrowser-update-stable.json`; on the beta channel also the release list `api.github.com/repos/degoya/rBrowser/releases` and the beta manifest of a release | At every start, and on **Check for rBrowser updates** (`⌘ , U`) | **Settings › General › Updates**: **Check for updates** (`updates.check`) at *Off* checks only when you ask; **Self-update** (`updates.enabled`) off fetches nothing at all |
| **Update download** | `github.com/degoya/rBrowser/releases/download/…` | On **Install and restart** (`⌘ , I`), or in the background with **Install updates automatically** (`updates.autoInstall`, off) | The same two switches |
| **Plugin catalog** | The official index `github.com/degoya/rBrowser/releases/download/plugin-index/rbrowser-plugin-index.json` and the packages it lists | When the first-start wizard shows its plugin choice, and when you install a chosen first-party plugin that the catalog offers in a newer version | **Settings › Plugins › Catalog**: **Prefer the plugin catalog** (`plugins.catalog.preferRepository`) off takes every first-party plugin from the package and reads the index only for a plugin the package does not carry |

The catalog is read at other times only when you ask: **Refresh** and **Install** in
**Settings › Plugins › Catalog**, the repositories you added (`plugins.catalog.repositories`),
**Check for plugin updates at start** (`plugins.catalog.checkOnStart`, off) and **Update plugins
automatically** (`plugins.catalog.autoUpdate`, off). See [Updates](updates) and
[Plugins](plugins#catalog).

## Only when you ask

| Connection | Endpoint | When | What goes out | Switch |
| --- | --- | --- | --- | --- |
| **Chrome Web Store** | `clients2.google.com`, `clients2.googleusercontent.com` | **Install** of an extension (`⌘ X W`, a project's recommendation you accept, or an agent's `extension_install`, which downloads first and installs only after your **Install**); **check for updates** (`⌘ X C`); at every start only with **Check for extension updates at start** (`engines.chromium.extensions.checkUpdatesAtStart`, off) | The extension id and the Chromium version | **Settings › Engines › Chromium/CEF › Install from the Chrome Web Store** (`engines.chromium.extensions.allowWebStore`) off |
| **WebKit** | `cdn.playwright.dev`, `playwright.download.prss.microsoft.com` | **Update engines (download WebKit)** (`⌘ V U`); never by an agent | The archive's address | Nothing is fetched before you run it; **WebKit** (`engines.webkit.enabled`) off keeps WebKit breakpoints in Chromium |
| **ffmpeg** | `github.com/BtbN/FFmpeg-Builds/releases/…` | **Video: download ffmpeg** (`⌘ X F`) | The archive's address | **Own ffmpeg** (`tools.ffmpegPath`): your own build, nothing is downloaded |
| **adb** | `dl.google.com/android/repository/…` | **Tools: download adb** (`⌘ X S`), when no installed adb is found; it shows Google's [terms for the Platform Tools](https://developer.android.com/tools/releases/platform-tools) and starts only after **Accept and download** | The archive's address | **adb path** (`engines.android.adbPath`) or an installed adb: nothing is downloaded |
| **cloudflared** | `github.com/cloudflare/cloudflared/releases/…` | The first **Present over the internet** after you agreed, when no cloudflared is found | The program's address | **cloudflared program** (`tools.cloudflaredPath`) |
| **Presentation over the internet** | A Cloudflare Quick Tunnel, `https://<random>.trycloudflare.com` | While a presentation you started runs | The presented page and every viewer's requests and IP address pass through **Cloudflare, Inc. (USA)** | **Settings › Security & Privacy › Portal and pairing › Present over the internet** (`portal.presentation.enabled`, off) and your consent in the Portal panel (`portal.presentation.consented`) |
| **Nu HTML Checker** | The address you set in **Nu HTML Checker address** (`html-validate.nuAddress`) | An HTML validation with **Validator** `nu` | The page's HTML | **Validator** (`html-validate.engine`) at `builtin`, the default, validates offline |

## Requests to the sites you test

These checks and tools request the site you work on - and, for the link check, every link of
the page, other hosts included - when you run them:

- the [SEO check](seo) and its crawl (pages, `robots.txt`, sitemaps, share images), the
  [security headers](security-headers) check, the outline's **Check links**
  ([Outline](devtools-panels#outline); also part of the outline check `⌘ K O` unless
  **Check links**, `outline.linkCheck.enabled`, is off) and
  [sitemap capture](sitemap-capture): no cookie and no credential of the views goes along,
  and a public site cannot send them to your own computer or local network;
- the [API client](api-client) and the [load test](load-test): the requests you
  write, to the hosts you allow;
- [Lighthouse](checks), in a browser of its own on your computer, against the page you
  check.

A plugin from outside the bundle reaches the network only with the right to fetch URLs, shown
before you install it ([What a plugin may do](plugins#what-a-plugin-may-do)).

## Listeners

These accept connections instead of making them. All are off until you switch them on, and an AI
agent can switch none of them on.

| Listener | Where | Switch |
| --- | --- | --- |
| **MCP server** | `127.0.0.1` only, with a token | **Settings › Automation › MCP › MCP server** (`mcp.enabled`, off) - see [MCP server](mcp) |
| **CDP proxy** | `127.0.0.1` only, with a token | **Settings › Automation › CDP proxy** (`cdp.enabled`, off) - see [Playwright](playwright) |
| **Portal** | One address in your local network, plain `http` | **Settings › Security & Privacy › Portal and pairing › Portal** (`portal.enabled`, off), then started by you - see [Portal](portal) |

What rBrowser keeps on your computer, and how to delete it, is in
[Data protection notes](data-protection).
