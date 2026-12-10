# Chrome extensions

rBrowser can load **Chrome extensions from unpacked folders** - a folder with a Manifest V3
`manifest.json` - into every Chromium view, and **install extensions from the Chrome Web Store**
by id or store URL. A project can recommend extensions it carries or names; rBrowser names them,
and you decide whether to add them.

Extensions run their code in every page of every Chromium view. Add only extensions you trust.

## Add an unpacked extension

| Keys | Command | What it does |
| --- | --- | --- |
| `⌘ X O` | `extensions.load_unpacked` | Pick an extension's folder (the one with `manifest.json`) and add it |
| `⌘ X A` | `extensions.add_recommended` | Add the project's recommended folders (below) |
| `⌘ X M` | `extensions.manage` | Open your list of extensions in the settings |

`⌘` is the leader `Ctrl+Shift+Space`. rBrowser checks the folder before adding it:

- `manifest.json` must declare **Manifest V3** (`"manifest_version": 3`) and a version Chromium
  accepts;
- an extension that asks for the **`debugger`** permission is refused - it could drive every view
  as DevTools do.

When you add a folder, rBrowser records a **digest of its files**; a folder with a link in it, or
with more than 5000 entries or 64 MiB, is refused. Chromium loads **rBrowser's copy** of the folder,
made at the start and checked against that digest - never the folder itself. If a file in the
folder changed since you added it (a `git pull`, an edit), the extension is not loaded and a
notice asks you to add the folder again (`⌘ X O`, or `⌘ X A` for a recommended one); the list in
`extension_list` names the reason. Extensions load when rBrowser starts, so a new one takes effect
at the **next start** of rBrowser; the notice says so.

Your list lives in your user settings: **Settings › Engines › Chromium/CEF › Unpacked
extensions** (`engines.chromium.extensions.unpacked`), each entry with its `path` and `enabled`.
Switch a single entry off there, or switch every extension off with **Chrome extensions**
(`engines.chromium.extensions.enabled`) - the list is kept. Both changes apply at the next start.

## Install from the Chrome Web Store

| Keys | Command | What it does |
| --- | --- | --- |
| `⌘ X W` | `extensions.install_web_store` | Install an extension by its id or store URL |
| `⌘ X C` | `extensions.check_updates` | Ask the Web Store for newer versions of the installed extensions |

The field **From the Chrome Web Store** under **Settings › Engines › Chromium/CEF** takes an
extension id (32 letters a to p) or the URL of its store page; **Install** runs the command, and
a notice follows. rBrowser then:

1. downloads the extension from Google's update server - only over `https`, only from
   `clients2.google.com` and `clients2.googleusercontent.com`, at most 5 redirects and 64 MiB;
2. checks the **CRX3 signatures**: the developer's key must hash to the id you asked for, and
   the Web Store's publisher key must have signed it; a file that fails either is refused and
   nothing is unpacked;
3. unpacks it under `%LOCALAPPDATA%\rBrowser\extensions\<id>\<version>\` (paths with `..`, a
   drive letter or an absolute start are refused, as are more than 10 000 files, 256 MiB, and
   two members whose names differ only in letter case), checks the `manifest.json` as for an
   unpacked folder, and loads it as one at the **next start**.

One install per extension runs at a time; a second one is refused while the first runs, in
another rBrowser window too.

**Updates.** `⌘ X C` asks the Web Store for every installed extension's version and downloads
only a newer one. An update is never installed by itself: a **bar over the toolbar** names the
extension and both versions, and only **Update** installs it; **Not now** or **Escape** declines,
and so does no answer within ten minutes. The bar takes the keyboard focus when it opens and,
once answered, gives it back to where it was. The same bar asks before an MCP client's install
(below). **Check for extension updates at start** (`engines.chromium.extensions.checkUpdatesAtStart`,
off) runs the check at every start.

**Switching it off.** **Install from the Chrome Web Store** (`engines.chromium.extensions.allowWebStore`,
on) hides the field and refuses both commands and the MCP tool; what is installed stays loaded.
**Chrome extensions** (`engines.chromium.extensions.enabled`) and **Install from the Chrome Web
Store** are protected: only a person changes them in the settings window; an MCP client's
`settings_set` on either is refused, on and off.

**When it fails**, the notice names the reason with its code: `extensions.web_store_off`;
`extensions.download_bad_id`, `download_host_not_allowed`, `download_too_many_redirects`,
`download_too_large`, `download_failed`; `extensions.crx_not_crx`, `crx_truncated`,
`crx_bad_signature`, `crx_id_mismatch`, `crx_no_developer_proof`, `crx_no_publisher_proof`;
`extensions.install_unsafe_path`, `install_too_many_files`, `install_too_large`,
`install_name_collision`, `install_in_progress`, `install_in_other_window`;
`extensions.manifest_*` as for an unpacked folder; and `extensions.declined` when the bar was
answered with **Not now**.

## Remove a Web Store extension

| Keys | Command | What it does |
| --- | --- | --- |
| `⌘ X X` | `extensions.remove` | Remove an extension installed from the Web Store, by its id or store URL |

Below the field, **Installed from the Chrome Web Store** lists every extension the store
installed with its name, version and state - *Loads at the next start*, or *Loaded; a removal
takes effect at the next start* - and a **Remove** button each. Removing deletes the extension's
folder under `%LOCALAPPDATA%\rBrowser\extensions\<id>\` with every version, the pointer to the
current one and the leftovers of a staged install; what this start loaded stays in the views
until the **next start**, and the notice says so. Unpacked folders are never removed - take them
out of your list instead.

A removal is refused while an install of the same extension runs (`extensions.install_in_progress`),
also in another rBrowser window (`extensions.install_in_other_window`), while **Install from the
Chrome Web Store** is off (`extensions.web_store_off`), and for an id the store never installed
(`extensions.not_installed`).

## A project's recommendations

A project can list extensions its team uses in `.rbrowser/config.json`:

```json
"extensions": [
  { "path": "tools/devtools-extension" },
  { "id": "nhdogjmejiglipccpnnnanhbledajbpd" }
]
```

- **Only in a trusted project.** In a restricted project the list is ignored, and the trust page
  shows it as blocked ([Workspace trust](workspace-trust)).
- **Never installed by itself.** In a trusted project rBrowser names the recommended extensions in
  a notice; `⌘ X A` adds the folders to your own list, and they load at the next start.
- A `path` must lie **inside the project**: `..`, an absolute path, a drive letter or a link out
  of the project is refused with a message.
- An `id` or store `url` of the Chrome Web Store is **installed** by `⌘ X A` like the folders are
  added, with the download and the checks above; one that fails does not stop the others, and the
  notice counts both. With **Install from the Chrome Web Store** off, the entries are only named.

Switch the notice off with **Offer a project's recommended extensions**
(`engines.chromium.extensions.offerProjectRecommendations`).

## Settings

Under **Settings › Engines › Chromium/CEF** (user settings):

| Setting | Default | What it does |
| --- | --- | --- |
| **Chrome extensions** (`engines.chromium.extensions.enabled`) | on | Load the unpacked extensions into the Chromium views; off loads none and keeps the list |
| **Unpacked extensions** (`engines.chromium.extensions.unpacked`) | empty | Your extension folders; MCP cannot change this list |
| **Offer a project's recommended extensions** (`engines.chromium.extensions.offerProjectRecommendations`) | on | Name a trusted project's recommendations in a notice |
| **Install from the Chrome Web Store** (`engines.chromium.extensions.allowWebStore`) | on | The field and the list below it, `⌘ X W`, `⌘ X C`, `⌘ X X`, recommended ids, `extension_install` and `extension_remove`; off hides and refuses them, installed extensions stay |
| **Check for extension updates at start** (`engines.chromium.extensions.checkUpdatesAtStart`) | off | Ask the Web Store at every start; an update still waits for your **Update** in the bar |

## For AI agents

`extension_list` reads the state: whether extensions are on, each folder of your list and each
extension installed from the Web Store (`source` `webStore`) with its name, version, id and
`path`, whether this start loaded it or why it was refused, whether a restart is needed, whether
the Web Store is allowed, and a trusted project's recommendations (a Web Store entry with
`installable` true).

`extension_install` (`id`: the extension id or its store page URL) downloads and checks a Web
Store extension and then **asks you in the window**: the bar names the extension and version,
and only your **Install** unpacks it; declined or unanswered for ten minutes answers
`extensions.declined`, and while the Web Store is off `extensions.web_store_off`.

`extension_remove` (`id`) names the extension and every version of it in the window and deletes
only on your **Remove**; declined or unanswered answers `extensions.declined`, an id the store
never installed `extensions.not_installed`, the Web Store off `extensions.web_store_off`, and
the answer says `restartNeeded` while this start keeps the extension loaded. No tool grants the
confirmation or loads an unpacked folder: that is always your command in rBrowser.

Over the [CDP proxy](playwright), extension pages and service workers are hidden: a
Playwright client sees only the views.

## Limits

- Chromium views only - not Firefox or WebKit.
- Not confirmed on Windows yet that extensions run in the views, and the Web Store install has
  not been run on Windows yet; the panels an extension adds to DevTools (Vue, React) do not show
  in rBrowser's DevTools - use rBrowser's own
  [Vue and React DevTools](devtools-panels#vue-and-react-devtools).
