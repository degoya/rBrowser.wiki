# Emulation

A breakpoint is more than a width. Each view gets its **own emulation**: colour scheme and other
media features, touch, user agent, language, network speed and request headers. rBrowser applies
it over the Chrome DevTools Protocol, again after every reconnect and when DevTools close.

## Where a view's emulation comes from

For each field, the first of these that sets it wins:

1. A **live change** from the toolbar, a key or MCP (until you reset the view).
2. The **breakpoint's own field** in `.rbrowser/config.json` (or `config.local.json`).
3. The breakpoint's **device preset** (`"device": "<id>"`, see below).
4. The **project defaults** under **Settings › Emulation** (the `emulation` object of the config).
5. The engine's own value.

```json
"emulation": { "reducedMotion": true },
"breakpoints": [
  { "id": "mobile", "device": "iphone-15",
    "colorScheme": "dark", "locale": "de-DE", "network": "slow-3g" },
  { "id": "desktop", "width": 1440, "height": 900, "media": { "forcedColors": "active" } }
]
```

A value rBrowser cannot use (a pixel ratio or text scale outside 0 to 10, a locale that is not
BCP 47, an unknown device ...) is an error naming the breakpoint and the field.

## The fields

| Field | What it emulates |
| --- | --- |
| `colorScheme` | `prefers-color-scheme`: `light` or `dark` |
| `reducedMotion` | `prefers-reduced-motion: reduce` when `true` |
| `media.reducedData`, `media.reducedTransparency` | `prefers-reduced-data` / `prefers-reduced-transparency: reduce` |
| `media.forcedColors` | `forced-colors`: `none` or `active` |
| `media.contrast` | `prefers-contrast`: `no-preference`, `more`, `less` or `custom` |
| `media.colorGamut` | `color-gamut`: `srgb`, `p3` or `rec2020` |
| `media.mediaType` | `screen` or `print` (print media) |
| `touch` | Touch events, `navigator.maxTouchPoints` and `pointer: coarse` |
| `mobile` | A mobile device: meta viewport and overlay scrollbars; follows `touch` when not set |
| `dpr` | Device pixel ratio; without one, the display's own |
| `userAgent`, `platform` | The user agent, `navigator.platform` and the client-hints platform |
| `locale` | `Intl`, `navigator.language` and the `Accept-Language` header |
| `textScale` | Accessibility font scaling; `1` is none |
| `safeAreas` | Insets of a notch or home indicator in CSS px: `top`, `right`, `bottom`, `left` |
| `orientation` | `portrait` or `landscape`; when it disagrees with width and height, they are swapped |
| `network` | `offline`, `slow-3g`, `fast-3g`, `4g`, or your own `{ "latencyMs", "downloadKbps", "uploadKbps", "offline" }` |
| `headers` | Extra request headers (see below) |

## Toolbar

The emulation buttons in the toolbar act on the **active view** and show its current state:
light colour scheme, dark colour scheme, reduced motion, and reset to the breakpoint.
**Shift-click** any of them to apply it to **every view**. The sun and moon are the **page colour
scheme**: they change what the pages see as `prefers-color-scheme`, not rBrowser's own theme,
which has a button of its own ([Theme or page colour scheme](toolbar#theme-or-page-colour-scheme)).

## Keys and MCP

| Keys | Command | What it does |
| --- | --- | --- |
| `⌘ V C` | `emulation.toggle_color_scheme` | Switches the active view between light and dark |
| `⌘ V M` | `emulation.toggle_reduced_motion` | Switches reduced motion for the active view |
| `⌘ V R` | `emulation.reset_view` | Drops the live changes: the view goes back to its breakpoint |
| `⌘ V E` | `emulation.set` | From the keyboard: opens **Settings › Emulation** |

`⌘` is the leader `Ctrl+Shift+Space` (see [Keyboard shortcuts](keyboard-shortcuts)).

All four commands are covered by the MCP tool `emulation_set`. It takes `target` (`"all"` or a
view id; the active view without one) and `fields`, the fields above:

```json
{ "target": "all", "fields": { "colorScheme": "dark", "network": "fast-3g" } }
```

It answers with the views it changed and whether a reload is needed (see
[MCP tools](mcp-tools)).

## Live, or after a reload

Emulation changes apply **live, without reloading the page**: the page keeps its state. The
user agent, platform, locale (`Accept-Language`) and headers reach the server only with the next
request, so a change to them puts *"Reload to see the whole change ..."* in the status bar;
reload when you are ready (`⌘ R R`).

## Project defaults

**Settings › Emulation** (sections **Defaults**, **Media features**, **Network throttling**) holds
the fields above, headers aside, for every breakpoint that does not set them itself. They are project settings,
stored in `config.json` or `config.local.json`, and a change applies to the open views at once
(see [Settings](settings)).

## Request headers

Headers come from **Settings › Network › Custom headers** (`emulation.headers`, every view) and
from a breakpoint's own `headers` (they win by name).

- Headers from `config.json` **and** `config.local.json` are sent only in a **trusted
  workspace**: a cloned project could commit either file. See [Workspace trust](workspace-trust).
- Headers you set live (toolbar, MCP `emulation_set`) are always sent.
- When the toolbar asks for a view's emulation, header values come back as `********`; a value
  set live is also kept out of the log.

## Location, time zone, CPU, offline and print

Five more things a view can pretend, per breakpoint in the config, for every view under
**Settings › Emulation**, or live by key:

```json
"breakpoints": [
  { "id": "mobile-ny", "device": "iphone-15", "timezone": "America/New_York",
    "geolocation": { "latitude": 40.71, "longitude": -74.01 } },
  { "id": "slow-phone", "device": "pixel-8", "cpuThrottling": 4 },
  { "id": "print", "media": { "mediaType": "print" }, "paper": "A4" }
]
```

| Field | What the page sees |
| --- | --- |
| `geolocation` | `navigator.geolocation` reports this position (`latitude`, `longitude`, `accuracy` in metres, 50 by default) without asking; only the page's own origin gets the permission |
| `timezone` | An IANA time zone (`America/New_York`) for `Intl` and `Date` |
| `cpuThrottling` | The CPU slowed by this factor (4 is four times slower; 1 to 100) |
| `offline` | `navigator.onLine` is `false` and requests fail; switching it off restores the network without a new view |
| `paper` with `media.mediaType: "print"` | A **print view**: `@media print` applies, and a side the breakpoint leaves out comes from the paper at 96 dpi (A4 794 px wide, Letter 816 px) |

| Keys | Command | What it does |
| --- | --- | --- |
| `⌘ V G` | `view.emulate.geolocation` | Switches the active view's location (to **Location of the shortcut**, `emulation.defaultGeolocation`, Berlin) |
| `⌘ V T` | `view.emulate.timezone` | Switches the active view's time zone |
| `⌘ V H` | `view.emulate.cpu` | Switches CPU throttling |
| `⌘ V L` | `view.emulate.offline` | Switches the active view offline |
| `⌘ V Y` | `view.add_print` | Adds a print view (A4 or Letter) to the grid |

Location presets besides Berlin, New York, Tokyo and Sydney are your own (**Location presets**,
`emulation.geolocationPresets`). MCP sets all five with `emulation_set` and `breakpoint_add`.

What each engine can do:

| Field | Chromium | Firefox | WebKit |
| --- | --- | --- | --- |
| Location | yes, live | where the installed Firefox supports it | yes |
| Time zone | yes, live | where the installed Firefox supports it | yes, the view's context is made again |
| CPU throttling | yes | no | no |
| Offline | yes, live | where the installed Firefox supports it | yes |
| Print view | yes | no | yes |

A field an engine cannot emulate is marked **not emulable** at the view
([Engines](engines#external-windows)). The values come back after a reconnect of the view
and after a restart of rBrowser, from the config.

## Device presets

Instead of typing a phone's values, name a **device preset** in the breakpoint:
`"device": "iphone-15"`. The preset fills the fields the breakpoint leaves out: width and height
(the preset's viewport), pixel ratio, user agent, platform, touch, orientation and safe areas;
phones and tablets count as `mobile`. Whatever the breakpoint sets itself wins:

```json
"breakpoints": [
  { "id": "phone", "device": "iphone-15" },
  { "id": "phone-wide", "device": "iphone-15", "width": 430 }
]
```

`phone` is 393 x 852 px, the preset's viewport; `phone-wide` is 430 x 852 px. A breakpoint
without `width` and `height` needs a `device`: with neither, or with a preset that is neither
built in nor in your own list, rBrowser does not apply the config and logs the breakpoint and
the field (`width`/`height`, or `device`); **Settings › Breakpoints** refuses such a change at
that field with the reason. The size counts everywhere a breakpoint's
size does: the grid and its cell labels, the size quick pick and `Leader ]` / `Leader [`, which go
by width.

rBrowser ships 16 presets (`crates/rb-config/data/devices.json`): `iphone-se`, `iphone-15`,
`iphone-15-pro-max`, `iphone-16-pro`, `pixel-8`, `galaxy-s24`, `galaxy-s24-ultra`, `ipad-mini`,
`ipad-air`, `ipad-pro-13`, `galaxy-tab-s9`, `surface-pro`, `laptop`, `macbook-air-13`,
`desktop-hd` and `desktop-qhd`. **Settings › Breakpoints & Devices › Device presets** lists the
presets in effect, grouped into phones, tablets and desktops, with size, pixel ratio and touch.

Add your own in your user settings (`%APPDATA%\rBrowser\settings.json`):

```json
"devices": { "replaceDefaults": false, "items": [
  { "id": "kiosk", "label": "Shop kiosk", "kind": "tablet",
    "viewport": { "width": 1080, "height": 1920 }, "dpr": 1, "touch": true } ] }
```

A preset needs `id`, `kind` (`mobile`, `tablet`, `desktop`), `viewport` and `dpr`; `label`,
`ua`, `platform`, `touch`, `orientation` and `safeAreas` are optional. An item with the id of a
built-in preset replaces it - breakpoints that name it then take your viewport and values;
`"replaceDefaults": true` uses only your own list. An item with an
empty id, a viewport side of 0 or over 10000 px, or a pixel ratio outside 0 to 10 refuses your
whole list; rBrowser keeps the previous one and logs why.
