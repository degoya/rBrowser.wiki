# Page API and message bus

Most pages need nothing from rBrowser: [sync](sync) works on any page. A page that wants to
know it runs in rBrowser, or that draws what sync cannot replay - a canvas app, a map, a game -
gets a small API in every view: `window.__rbrowser`.

## `window.__rbrowser`

A frozen object with the view's facts, present in every view's page (top frame), absent outside
rBrowser and when **Page API** (`pageApi.enabled`) is off:

| Field | What it is |
| --- | --- |
| `id` | The view id, the `target` MCP tools use |
| `label` | The breakpoint label, or the size after a free size |
| `width`, `height` | The emulated size in CSS pixels |
| `index` | The view's place in the grid, from 0 |
| `engine` | `chromium`, `firefox` or `webkit` |
| `emulation` | `dpr`, `mobile`, `touch`, and where set `orientation`, `colorScheme`, `reducedMotion`, `locale` |
| `bus` | The message bus (below) |

When the view's breakpoint or emulation changes, rBrowser replaces the object and fires
`rbrowser:viewchange` on `window`, with the new object as `event.detail`:

```js
if (window.__rbrowser) {
  console.log(`view ${window.__rbrowser.label}: ${window.__rbrowser.width} px`);
  window.addEventListener('rbrowser:viewchange', (event) => relayout(event.detail.width));
}
```

The repository has a TypeScript declaration to copy into your project: `agent/types/rbrowser.d.ts`.

## The message bus

The bus carries a message from the page in one view to **the same page in every other view**:

```js
const bus = window.__rbrowser?.bus;
bus?.on('canvas:pan', (delta, meta) => pan(delta.x, delta.y));   // meta.from: the sending view
canvas.addEventListener('pointermove', (e) => bus?.send('canvas:pan', { x: e.movementX, y: e.movementY }));
```

| Call | What it does |
| --- | --- |
| `bus.send(type, payload)` | Sends `payload` (anything JSON can carry) as `type` (1 to 64 of `A-Z a-z 0-9 _ . : / -`). Returns `false` when the bus is off or the view sent too many messages this second (the message is dropped); throws for a bad type, a payload JSON cannot carry, or one over the size limit |
| `bus.on(type, handler)` | Calls `handler(payload, meta)` for every message of `type` from another view; `meta.from` is the sending view's id, `null` when rBrowser sent it |
| `bus.off(type, handler)` | Stops calling `handler` |

Rules that keep it safe:

- A message reaches only pages of the **same origin** as the sender, never the sender itself, and
  never another site.
- Every message is checked three times - in the page, in the sync agent and in rBrowser's core -
  for its type, its size (**Largest payload**, `bus.maxPayloadBytes`, 64 KiB) and the rate
  (**Messages per second**, `bus.maxPerSecond`, 100 per view).
- The page runs with its own permissions only; the bus gives it no access to rBrowser, other
  sites or the file system.

An AI agent can send a message to the views with the MCP tool `bus_send`.

## The user-agent suffix

With **User-agent suffix** (`pageApi.uaSuffix`, on) every view's user agent, an emulated one too,
ends in `rBrowser/<version>`, so a server or your analytics can tell rBrowser's traffic apart.

## Switching it off

| Keys | Command | Setting |
| --- | --- | --- |
| `⌘ S A` | `page_api.toggle` | **Page API** (`pageApi.enabled`): no `window.__rbrowser`, no bus; applies from the next page load |
| `⌘ S B` | `bus.toggle` | **Message bus** (`bus.enabled`) |
| `⌘ S I` | `page_api.toggle_ua_suffix` | **User-agent suffix** (`pageApi.uaSuffix`) |

All are project settings under **Settings › Sync › Message bus** and **Page API**; MCP changes them
with `settings_set`.

Firefox windows have no page API and no bus yet.
