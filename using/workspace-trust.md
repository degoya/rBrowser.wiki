# Workspace trust

A project's `.rbrowser/` folder is checked in and shared. That is the point - the team works
with one setup - but it also means that a repository from someone else can bring things that
run code or redirect your traffic. So rBrowser opens every project **restricted** until you
trust it.

## What loads, and what waits for trust

An untrusted project still shows your site in its grid:

| Loads without trust | Blocked until you trust the project |
| --- | --- |
| Breakpoints | Flows (`.rbrowser/flows/`) |
| Layout | Snippets (`.rbrowser/snippets/`) |
| Environments | Project plugins (`.rbrowser/plugins/`) |
| Emulation, without request headers | Mocks (`.rbrowser/mocks/`) |
| | Page scripts (`.rbrowser/scripts/`) |
| | Request headers (`emulation.headers`, `breakpoints[].headers`) from `config.json` **and** `config.local.json` |
| | Extension recommendations (`extensions`, see [Chrome extensions](extensions)) |
| | The network overrides `network.ignoreCertificateErrors`, `network.proxy` and `network.hostResolverRules`, from `config.json` and `config.local.json` |

Plugins hold back too: in an untrusted project the [storage panel](devtools-panels#storage)
applies no pinned values, as a repository could commit `.rbrowser/out/storage-panel/pins.json`.

`config.local.json` is protected too: it is meant to stay on your machine, but a repository can
commit it like any other file.

Trust never lifts the local-only rule: even in a trusted project, `network.ignoreCertificateErrors`
and `network.proxy` count only from `config.local.json`; in `config.json` they are ignored with a
warning. `network.hostResolverRules` counts from either file once the project is trusted.

Headers you set live (with [emulation](emulation), `emulation.set`) are sent in an untrusted
project as well; only the headers from the project's files wait for trust.

## The badge in the toolbar

While the open project has blocked parts, the [toolbar](toolbar) shows the badge **Restricted:
N blocked**. Click it to open the trust dialog. A project with nothing to protect shows no badge.

## The trust dialog

The dialog opens in the settings window. Open it from the badge, with `⌘ , T`
(`trust.show`) or with `⌘ , G` (`trust.grant`). `⌘` is the leader `Ctrl+Shift+Space`.

It shows the project folder, its status and the list of **protected parts**, each with its kind
(Flow, Snippet, Project plugin, Mock, Page script, Request headers, Extension recommendations,
Ignore certificate errors, Proxy, Host resolver rules) and its path. Then:

For each **project plugin** the dialog also lists the rights its manifest declares - before you
trust anything. The rights that give a plugin the most power carry a **Risky** badge with the
reason in words (not only a colour):

- `evaluate`: runs scripts in the views, with full control of the page, its requests and cookies;
- DevTools protocol domains that control the page or read its traffic (`DOM`, `Debugger`,
  `Fetch`, `Input`, `Network`, `Page`, `Runtime`);
- `network-rules`: mocks, blocks or rewrites every request of the views;
- `console-logs`: reads every console message of the views, tokens and personal data included;
- `consent-probe`: has rBrowser load web pages in a fresh, temporary session and report their
  requests, cookie names and storage keys ([Plugins](plugins#what-a-plugin-may-do));
- `sidecar` (and each of its methods): runs Lighthouse and Playwright in Node, outside the
  plugin sandbox. A plugin's Lighthouse runs stay on the sites the views show unless a person
  switches on **Lighthouse on any address** ([Plugins](plugins#what-a-plugin-may-do)).

- **Trust this project** trusts it. The blocked parts become active; request headers reach the
  views at once, and the project's plugins load at once, without a restart
  ([Live loading](plugins#live-loading)).
- **Stay restricted** keeps everything blocked. Nothing is stored; the badge stays.

`trust.grant` never trusts by itself: it only opens the dialog. The button in the dialog is the
only way to trust a project.

## What rBrowser remembers

A decision is stored for the **project folder** together with a **SHA-256 over its protected
parts**, in `trust.json` beside your user settings (`%APPDATA%\rBrowser\`). It is written under a
file lock, so two rBrowser windows deciding at once lose nothing.

- A change to a protected part - a new or edited flow, a different header, a new proxy - changes
  the hash, so rBrowser asks again and the project is restricted until you decide.
- A change to breakpoints, the layout or environments, reordering breakpoints or reformatting
  `config.json` changes nothing: no new question.

## Links in protected folders

A symbolic link (on Windows also a junction) inside a protected folder such as
`.rbrowser/flows/`:

- **pointing inside the project** counts by the content it leads to, like a normal file or
  folder; when that content changes, rBrowser asks again;
- **pointing out of the project, or nowhere**, cannot be pinned by the hash. As long as such a
  link exists, the project stays untrusted and the dialog refuses to trust it. Remove the link
  or replace it with the files themselves.

## Network overrides need a restart

`network.ignoreCertificateErrors`, `network.proxy` and `network.hostResolverRules` are switches
of the browser process. When trust changes for a project that has them, a notice says so: they
take effect (or stop) the **next time rBrowser starts**. The dialog says the same below the
list.

## Revoke trust

**Settings › Security & Privacy › Workspace trust** lists every trusted project with the date it
was trusted. **Revoke** blocks its protected parts again; the network overrides stop at the next
start. `⌘ , V` (`trust.revoke`) revokes the open project.

**Settings › Project › Workspace trust** shows whether the open project is trusted or runs
restricted, with the same dialog.

## Only a person can trust

No MCP tool, no command and no setting grants trust. The decisions live only in `trust.json`,
never in a settings key, so a settings change cannot reach them. The `trust.*` commands have no
MCP tool.

See also: [Settings reference](settings), [Configuration](configuration),
[Keyboard shortcuts](keyboard-shortcuts).
