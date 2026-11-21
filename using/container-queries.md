# Container queries

Container queries made as visible as media queries: every size container framed in every view
with its name, its size and the `@container` conditions that match now; every condition of the
page with its bounds; and a container's width dragged to try its rules without changing the
view. It comes with the first-party plugin `container-queries`.

## Open it

| Keys | Command | What it does |
| --- | --- | --- |
| `⌘ O U` | `plugin.container_queries.overlay` | Shows or hides the container overlay in every view |
| `⌘ B C` | `plugin.container_queries.analyze` | Opens the **Container queries** panel and analyzes the container queries of every view |

`⌘` is the leader `Ctrl+Shift+Space`. Both are in the [command palette](command-palette).

## The overlay

Every element with `container-type: size` or `inline-size` gets a frame with a label: its
`container-name`, its inline and block size in px, and the `@container` conditions that match it
now. The overlay is the same in every view, so each breakpoint shows which rules its containers
take.

**Drag a container's width.** Each frame has a handle on its right edge: drag it to give that one
element another width - the view keeps its size - and watch which `@container` rules start or
stop matching. rBrowser sets the width as an inline style on the element only and remembers what
it replaced; a **double-click** on the handle puts it back. From the keyboard, the panel has a
width field per container and view (Enter applies it).

## The panel

**Analyze** reads every view. The panel then shows:

- **Conditions** - every `@container` condition of the page once, with its name, the query and
  its bounds in px;
- **Containers** - each container per view: its size, the conditions that match, and the **Next
  bound** below and above its current width - how far it can shrink or grow before a rule
  switches;
- which breakpoints switch a container: *Switches between Tablet and Desktop: gains ...,
  loses ...*.

**Show the containers in every view** switches the overlay; **Reset this width** and **Reset
every width rBrowser set** undo the dragged widths. Stylesheets from another origin without CORS
cannot be read: the panel says how many, and their `@container` rules are missing. Style queries
(`@container style(...)`) are listed as **Not evaluated**.

## Settings

Under **DevTools & Debugging › Container queries** ([reference](settings#container-queries)):

| Setting | Default | What it does |
| --- | --- | --- |
| **Container labels** (`container-queries.overlay.labels`) | on | Shows each container's name, size and matching conditions beside its frame; off leaves the frames and the handles |
| **Container frame colour** (`container-queries.overlay.color`) | `#0d9488` | The colour of the frames, labels and drag handles |

## For AI agents

`containers_overlay` (`target`, `on`) shows or hides the overlay; `containers_analyze`
(`target`) answers the conditions with their bounds and each container per view with its size,
matching conditions and next bounds; `containers_resize` (`target`, `path` as
`containers_analyze` names it, `width` or `reset: true`) sets or resets one container's width.
See [MCP tools](mcp-tools).
