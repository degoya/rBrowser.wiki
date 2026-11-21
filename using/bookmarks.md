# Bookmarks

Project bookmarks are the pages your team checks again and again - the checkout, the account
page, the one product with the long name. They live in the project config, so everyone who opens
the project has them, and a bookmark by path follows the [environment](sessions-and-environments)
you are in.

## In the config

```json
"bookmarks": [
  { "id": "checkout", "label": "Checkout", "path": "/checkout", "group": "Shop", "shortcut": "Alt+F7" },
  { "id": "product",  "label": "Long product name", "path": "/p/42?variant=xl", "group": "Shop" },
  { "id": "docs",     "label": "Design system", "url": "https://design.example.com" }
]
```

| Field | What it is |
| --- | --- |
| `id` | Unique; `config.local.json` changes or adds a bookmark by it |
| `label` | The name in the list and in the command palette |
| `path` | A path (query and hash allowed), put after the URL of the environment in effect: `/checkout` opens `http://localhost:5173/checkout` on `local` and `https://staging.example.com/checkout` on `staging` |
| `url` | An absolute `http` or `https` URL, the same in every environment |
| `group` | The group the toolbar list files it under |
| `shortcut` | A direct key that opens it |

A bookmark has exactly one of `path` and `url`; one with both, or with another kind of address,
is left out with a message, and the rest of the config stays valid. A `path` starts with a
single `/` and holds no backslash or space: `//host` and `/\host` would name another host and
are a config problem, never opened. `config.json` holds the team's
bookmarks, `config.local.json` your own (**Settings › Project › Bookmarks**).

## Open a bookmark

- The **Bookmarks** pulldown in the toolbar, grouped by `group`. A bookmark that follows the
  environment reads `Label - /path`. The menu shows up to 100 lines; a longer list ends in a line
  that opens the search below ([Toolbar](toolbar#the-pulldowns)).
- `⌘ P B` (**Open bookmark**): a quick pick with search.
- The [command palette](command-palette): "Open bookmark: Checkout".
- The bookmark's own `shortcut`.

The bookmark opens in every view, like an address typed in the toolbar; a view whose navigation is
[decoupled](sync#a-view-on-its-own-page) and active opens it alone.

## Bookmark this page

`⌘ P K` (**Bookmark this page**) saves the active view's page. With **Follows the environment**
on, the bookmark stores only the path - not the host - when the page lies under the environment
in effect, or under another environment with the same base path. One bookmark then serves local,
staging and production: switch the [environment](sessions-and-environments) and the same
bookmarks open there. A page that belongs to no environment of the project keeps its whole URL,
and the status bar says so. Off, the bookmark stores the whole URL. The switch **Share with the
team (config.json)** decides where it goes: on (the default), into `config.json`, to commit;
off, into your own `config.local.json`. The file keeps its formatting.

**New bookmarks follow the environment** (`bookmarks.followEnvironment`, Settings › Project ›
Bookmarks, on) is what the switch starts with.

**Bookmarks you already have.** `⌘ P P` (**Make the bookmarks follow the environment**,
`bookmarks.make_relative`) turns every bookmark whose URL lies under an environment of the
project into a path; the status bar says how many changed. Bookmarks of other hosts stay as they
are.

The new bookmark is in the **Bookmarks** list at once, without a restart: rBrowser reads the
config again right after it wrote the file, so this holds for a project on a WSL share too, where
the file watcher hears nothing.

## Shortcuts of bookmarks

A bookmark's `shortcut` is checked like any other key: one that the browser, DevTools or Windows
needs (on the reserved list, such as `Ctrl+T`) or that another command already uses is **not in
force**, and a notice names the bookmark and the reason. The shortcut editor shows which keys are
free.

## For AI agents

`bookmarks_list` answers every bookmark with its path or URL and the URL it opens on the
environment in effect; `bookmarks_make_relative` converts the existing ones as `⌘ P P` does.
`navigate` opens one by its URL, and `config_set` adds one.
