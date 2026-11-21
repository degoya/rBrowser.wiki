# Todo lists

> **Built for 1.1, not accepted on Windows yet.** The `todo` plugin is bundled with
> rBrowser.

Keep the project's `.todo` files without leaving the browser: the **Todo** panel shows every
`.todo` file of the project as a checklist - check todos off, add new ones, change, move and
delete them, and archive what is finished. The files are in the format of **Todo+**, the VS Code
extension (`fabiospampinato.vscode-todo-plus`), so the same file is kept in VS Code and in
rBrowser: whatever the panel does not change stays exactly as it was, byte for byte.

| Keys | Command |
| --- | --- |
| `Ctrl+Shift+Space X T` | Show the todos |
| `Ctrl+Shift+Space X N` | Add a todo (the panel opens at the new-todo field) |
| `Ctrl+Shift+Space X V` | Archive the finished todos (every file) |

## The format

```text
Website:
  ☐ Write the landing page @high @est(2h)
  ✔ Pick the colours @done(26-11-14 09:30)
  ✘ Use a carousel @cancelled(26-11-12 18:00)
  Design: @critical
    ☐ Icons for the nav bar @today
      A note: a line without a symbol.

## Ratios / Images
☐ Hero image 16:9
☐ Teaser ratios

Archive:
  ✔ Ship the beta @done(26-10-01 12:00) @project(Website)
```

- **Projects** are lines ending in `:` (tags may follow), nested by indentation.
- **Headings** are Markdown headings: one to six `#`, a space and a text (`## Ratios / Images`),
  indented by three spaces at most; closing `#`s (`## Header ##`) are not shown. A `#` without a
  space after it (`#tag`), `#`s without a text and seven `#` are notes. Headings do not nest by
  indentation: the todos below a heading stay at the level they are written at.
- **Todos** start with a symbol: open `☐`, done `✔`, cancelled `✘`. The other symbols Todo+ reads
  are read too - `-`, `[ ]`, `[x]`, `[-]`, `+`, `x` and more; a changed todo keeps its style
  (`[ ]` becomes `[x]`), others get Todo+' symbols.
- **Tags** are `@name` or `@name(value)`: `@critical`, `@high`, `@low`, `@today`, `@est(...)`,
  `@started(...)` and your own. The panel shows them as badges and filters by them.
- **Notes** are all other lines; `*bold*`, `_italic_` and `` `code` `` stay as written.

Checking a todo writes `@done(<time>)`, cancelling it `@cancelled(<time>)` - in your computer's
local time and the **Time stamp** format (Todo+' `26-11-16 14:05` by default). Opening it again
removes the tag. **Archive** moves done and cancelled todos (with what is indented below them)
into the `Archive:` project at the end of the file, tagged `@project(Website.Design)` with the
projects they came from - as Todo+ does; `Archive:` is made when the file has none.

## The panel

Each file is a section with its path and how many todos are open and done:

- **headings and projects stand out**: a heading is shown without its `#`s in one of six clearly
  different sizes - level 1 the largest, levels 1 and 2 underlined (level 1 more strongly),
  level 6 small and in capitals - each level with its own weight and room above it; a project is
  bold with its folder icon, the top-level projects larger than the nested ones;
- the **checkbox** checks a todo off or opens it again (a cancelled one shows a cross);
- the **new-todo field** adds a todo with Enter where **Add to** says - the top level, a project
  or a heading (headings are listed with their `#`s); below a heading it goes after the
  heading's own lines, before the next heading (see
  [sections](#adding-to-a-section-and-the-section-filter));
- the row's icons **cancel** or open again, **edit** in place (Enter saves, Esc keeps the old
  text; a heading is edited as its whole line, `## ...`, so its level can change too), **move** up
  and down past the neighbour on the same level (a project moves with its todos, a heading with
  its own line only), and **delete** - the panel asks first and says how many lines below go with
  it (deleting a heading deletes its line, the todos below it stay);
- the **Archive** project is folded at the end of each file;
- **Filter by tag** shows only the todos carrying one tag.

A project without `.todo` files shows an empty list; the first todo you add starts `TODO.todo`
in the project folder.

## Adding to a section, and the section filter

The **Add to** choice next to the new-todo field lists the top level, every project and every
Markdown heading. The choice also filters the list:

- With a heading chosen, the list shows the heading and everything below it, up to the next
  heading of the same or a higher level.
- With a project chosen, the list shows that project and its todos.
- **Top level** shows the whole file.

While a section is chosen, a chip **Only ...** sits under the field. Clicking it shows the whole
file again.

To add a heading, write it in the new-todo field the way Markdown does: one to six `#`, a space
and the text, for example `## Sprint 12`. It is added as a heading line without a checkbox:

- with **Top level** chosen, at the end of the file before `Archive:`,
- with a heading chosen, after that heading's section,
- with a project chosen, inside the project.

The new heading is then chosen in **Add to**, so the next todos you write go below it. `#tag`
(no space) is an ordinary todo.

## Searching the todos

The search field above the files finds todos as you type. `Ctrl+F` anywhere in the panel puts
the caret into it; `Esc` in the field, or the clear button at its end, empties it.

- Every word you type has to match: a todo shows when its text, or the name or value of one of
  its tags, contains each word. Case and accents do not count: `creme` finds `Crème brûlée`.
- A word that starts with `@` searches the tags: `@high` finds todos tagged `@high`, `@done` the
  checked ones, `@ow` everything tagged `@owner(...)`. It matches a tag whose name starts with
  the word.
- **Only open** shows the open todos alone - with a search, the open ones among its matches.
- Each match keeps the headings, projects and parent todos above it, so you still see where it
  stands; the words found are marked, and a tag the search found is highlighted.
- The search applies within the section chosen in **Add to**, and next to the tag filter. The
  chip **Only ...** and the search clear separately.
- A file or section without a match says so; its new-todo field stays.
- The search and **Only open** stay while you switch to another panel and back.

## Finding the todo files

The panel looks for the project's `.todo` files (**Todo files**, `**/*.todo` by default) by going
through the project's folders from the root. It does not go into:

- the folders of **Folders left out** (`node_modules`, `.git`, `vendor`, `dist`, `build`,
  `target` and other build output by default),
- hidden folders below the project root (any folder whose name starts with `.`, such as `.idea`
  or `.cache`),
- folders that the project's `.gitignore` files ignore - the root's file and the ones in
  subfolders. A todo file that git itself ignores, such as a personal `TODO.todo`, is still found
  when its folder is searched.

These folders are skipped by name, so a large `node_modules` costs nothing. If you keep todos in
a hidden or ignored folder, name it in **Todo files** (for example `.plans/*.todo`); it is then
searched anyway.

The panel searches once when it opens, and again when you click **Reload**. When you switch to
another panel and back, the list is already there.

## When a file changes elsewhere

The panel never overwrites a change it has not seen. Every change carries the version of the file
the panel showed; when you saved the file in an editor meanwhile, nothing is written, the panel
reads the file again and says *A file changed elsewhere; shown as it is now* - do the change
again on what you see. Every **Read again every** seconds the panel checks the files it shows
and reads a file again only if it has changed, so an editor's change shows up by itself;
**Reload** searches the project for new `.todo` files too.

## Workspace trust

Reading todo files works in any project. **Changing them needs workspace trust** - in an
untrusted project the panel says *Todo files are changed only in a workspace you trust* (see
[Workspace trust](workspace-trust)). The plugin can write `.todo` files only - never anything
in `.git` or `.rbrowser` - and only in the open project. A project plugin that asks to change
project files (`project-write`) is marked risky in the trust dialog, with the files it may change.

## Settings

Settings > Project > Todo:

| Setting | Default | What it does |
| --- | --- | --- |
| Todo files (`todo.files`) | `**/*.todo` | Which `.todo` files are shown, as globs (`docs/**/*.todo`) |
| Folders left out (`todo.exclude`) | `node_modules`, `.git`, build output (`target`, `dist`, `build`, `out`, `.next`, `.nuxt`, `.output`, `.svelte-kit`), `vendor`, `.venv`, `__pycache__` | Folders never searched, by name; `.git` and `.rbrowser` never are anyway |
| Time stamp (`todo.timestampFormat`) | `26-11-16 14:05 (Todo+)` | The time of `@done(...)` and `@cancelled(...)` |
| Hide finished todos (`todo.hideDone`) | off | Shows only what is left to do |
| Hide the archive (`todo.hideArchive`) | off | Hides the `Archive:` project |
| Read again every (`todo.refreshSeconds`) | 5 | Seconds between the panel's reads; 0 only on Reload |

## MCP

An AI agent keeps the same files: `todo_list` answers in pages that fit one answer - without `file` each file's path, `rev` and counts, with `file` that file's items (line, depth, kind - `project`, `heading`, `task` or `note` - state, a heading's `level` 1 to 6, text - a heading's without its `#`s, `raw` the whole line - tags, project; `cut` marks a line too long for one answer, shown shortened); `next` is the `from` of the following page, passed along with the first page's `rev`, and a file that changed in between is refused, so start again without `from`. `todo_add` (`text`, optionally `file`, `project` or `under` - the line of a project, a todo or a
heading),
`todo_toggle` (`file`, `line`, optionally `state` and `utcOffset`), `todo_edit` (`file`, `line`,
`action`: `text`, `delete`, `up`, `down`) and `todo_archive`. The writing tools work only in a
trusted workspace; pass `rev` from `todo_list` to refuse a change to a file that changed since.
An open panel shows such a change at once.

`todo_add` takes a `text` that is a Markdown heading as a heading too, so an agent can plan in
two steps: `todo_add { "text": "## Sprint" }` answers the heading's `line`, then
`todo_add { "text": "Plan it", "under": <that line> }` adds a task below it. `todo_list` searches
the folders as the panel does (hidden and git-ignored folders are skipped).

`todo_list` takes a `query` with the same rules as the search field (`@name` for tags, no case or
accents, every term must match). With `file` it answers the matches with their headings,
projects and parent lines; each item says `match: true` for a match and `false` for the context
around it, and `matches` counts the matches. Without `file` it lists only the files with a
match, each with its `matches`, so an agent reads those files next with the same `query`.
See the [MCP tool reference](mcp-tools).
