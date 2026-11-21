# Command palette

The command palette finds and runs anything rBrowser can do by typing a few letters: a command, a
view, a size, a layout, an environment, a bookmark or a setting.

## Open it

Press the leader twice - `Ctrl+Shift+Space Ctrl+Shift+Space` - or `⌘ V P`. The palette opens in a
small window of its own under the toolbar; the grid does not move or resize, so the pages in the
views see no resize. `Escape` closes it and gives the focus back to where it was.

## Find and run

Type to search; letters match in order, word starts and runs score higher, and your recent entries
come first (**Recent entries**, `palette.recentCount`, 8).

| Key | What it does |
| --- | --- |
| `Up`, `Down` | Choose an entry; `Up` on the first goes to the last match |
| `Page Up`, `Page Down` | Move ten entries |
| `Enter` | Run it |
| `Ctrl+Enter` | Open the entry's command in the shortcut editor, to change its key |
| `Backspace` | In an empty field, go back from a second step |
| `Escape` | Close, or go back from a second step |

`Home` and `End` move in the search field. With the mouse, the entry under the pointer is the
chosen one, and a click runs it.

Some entries ask for a second step, such as **Set view to ...**: the step's name stands above the
search field with a back button (arrow left) that returns to all commands, like `Backspace` in an
empty field.

A first character narrows the search (**Search prefixes**, `palette.prefixes`, on):

| Prefix | Lists only |
| --- | --- |
| `>` | Commands |
| `@` | Views |
| `#` | Settings - the entry opens the settings window at that key |

## What is in it

- **Every command** of rBrowser and its plugins, with its shortcut, so the palette also teaches the
  keys.
- **Views**: "Focus mobile (393 x 852)".
- **Set view to ...**: the project's breakpoints, the device presets, the CSS breakpoints the
  analyser found, and a free size typed as `500x800` or `500x800@2` - for the active view.
- **Layout presets** and **environments**.
- **Bookmarks**: "Open bookmark: Checkout" (see [Bookmarks](bookmarks)).
- **Settings**: every settings key, as a link into the settings window.
- **New view size …** (`⌘ V *`): **Custom size…** first, then the hidden breakpoints, the
  detected CSS breakpoints and every device preset; a typed `1440x900` reads **New view: 1440 x
  900** (see [Add and remove views](grid-and-views#add-and-remove-views)).

The list scrolls. A long one lists its first 50 entries, more as the selection moves past them;
below it the palette names how many more match ("120 more matches: type to narrow the list"). The
selection stays on its entry while the list updates.

**Show descriptions** (`palette.showDescriptions`, on) shows the selected entry's command id, a
setting's text or a view's address. All three palette settings are user settings under
**Settings › Keyboard Shortcuts › Command palette**.

The palette is a person's tool; an AI agent lists the commands through MCP instead (see
[MCP server](mcp)).
