# Architecture

rBrowser is one Windows process tree around the Chromium Embedded Framework (CEF), written in Rust:

- **One window** with a shell UI (Vue 3 + Nuxt UI) at the top and a **grid of Chromium views**,
  one per breakpoint, laid out with CEF Views (Alloy style, nested box layouts). Each view
  emulates its breakpoint and is scaled to fit its cell.
- **Sync:** an agent script in an isolated world reports navigation, scroll, clicks, input and
  hover; the core replays them as real input in every other view (see
  [the sync agent](#the-sync-agent) below).
- **CDP** runs over in-process pipes — no open debugging port. External tools (Playwright, the
  MCP server's clients) reach the views through a token-protected proxy on 127.0.0.1 that hides
  rBrowser's own UI.
- **Firefox** (the installed one) and **WebKit** (Playwright build) run as external, synced
  windows; Firefox is driven over WebDriver BiDi.
- **The Node sidecar** - a bundled, pinned Node runtime with `playwright-core`, spoken to with
  JSON-RPC over stdio - runs WebKit, flows and Lighthouse; it starts only when one of them is
  needed and opens no port ([Engines](engines#the-node-sidecar)).
- **Plugins** are signed WebAssembly components; most features ship as first-party plugins.
- **`rbrowser-wsl`**, a small Linux helper, watches files of WSL projects and tunnels CDP into
  WSL when its networking is NAT.

## The sync agent

The sync agent (`agent/` in the repository, TypeScript, one 13 kB bundle) is the part of sync
that runs inside each view; its protocol is versioned (version 1).

**Injection.** For every view, and through CDP auto-attach for every out-of-process iframe, the
core adds a binding `__rbEmit` that exists only in the isolated world `rbrowser`, and registers
the bundle with `Page.addScriptToEvaluateOnNewDocument` in that world, so it runs in every frame
of every new document and at once in the current ones. The page's main world sees neither the
agent nor the binding, and the page's Content Security Policy does not apply. The bundle is
compiled into the app; the Windows package refuses to build without it.

**Agent to core.** Every message is JSON passed to the binding. The core treats it as untrusted
input: at most 256 KiB, strict types, the protocol version checked. Messages are `ready` (once
per document) and `event`. The events, each behind its `sync.*` switch: `pointer` (down/up),
`click`, `dblclick`, `contextmenu`, `hover` (only when the element under the pointer changes, at
most one per `sync.hoverThrottleMs`, the last one always sent), `wheel` and `scroll` (summed or
sampled every 16 ms), `keydown`/`keyup`, `input`, `change`, `submit` and `focus`. The rules:

- only the **active view** captures; the others only resolve;
- only **trusted** events (`isTrusted`): what a page script dispatches runs in every view anyway;
- **no echo**: before the core replays into a view it sets a replay marker, and that view
  captures nothing until it ends (at most 10 s);
- **password fields** mark their input and keys `sensitive`: the values travel to the other
  views but are masked in every log, in Rust's `Debug` output, for MCP and for the recorder;
  file inputs never carry a value.

**Element targets.** An event names its element as a selector plus a relative offset inside the
element (0 to 1 per axis), and the chain of open shadow hosts. The selector kinds, the first
that finds the element winning: `data-testid`, role + accessible name, a stable unique id,
tag + text, CSS path. Generated names (CSS-in-JS and CSS-module classes, hashes, state classes,
`useId` ids, UUIDs) are never used. Every kind carries the CSS path as its fallback.

**Core to agent.** The core calls the agent's frozen handle with a JSON command: `configure`
(active or not, the capture switches, the hover throttle), `replay` (the marker), `resolve` and
`ping`. `resolve` finds the element's matches, takes the visible one - the responsive twin, such
as the mobile copy of a link - scrolls it into view when needed and answers `ok` with
coordinates, or `not_found` / `not_visible`, which makes the view **desynced**. The replay itself
is real input from the engine, never a JavaScript event.

The protocol's types exist twice - `agent/src/protocol.ts` and the crate `rb-sync` - and are held
together by shared JSON fixtures that both test suites read.
