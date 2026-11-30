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

A value rBrowser cannot use (a pixel ratio outside 0.25 to 10, a width or height over
10000 CSS px, a text scale outside 0 to 10, a locale that is not BCP 47, an unknown device ...) is
an error naming the breakpoint and the field.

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
| `mobile` | A mobile device: meta viewport and no scrollbars taking layout room (see [Scrollbars](#scrollbars)); follows `touch` when not set |
| `dpr` | Device pixel ratio, 0.25 to 10; without one, the display's own |
| `userAgent`, `platform` | The user agent, `navigator.platform` and the client-hints platform |
| `locale` | `Intl`, `navigator.language` and the `Accept-Language` header |
| `dir` | The page's text direction on `<html dir>`: `ltr`, `rtl` or `auto` (Chromium views) |
| `lang` | The page's language on `<html lang>`, a BCP 47 tag such as `ar` or `de-DE` (Chromium views) |
| `textScale` | Accessibility font scaling; `1` is none |
| `safeAreas` | Insets of a notch or home indicator in CSS px: `top`, `right`, `bottom`, `left` |
| `orientation` | `portrait` or `landscape`; when it disagrees with width and height, they are swapped |
| `network` | `offline`, `slow-3g`, `fast-3g`, `4g`, or your own `{ "latencyMs", "downloadKbps", "uploadKbps", "offline" }` |
| `headers` | Extra request headers (see below) |

### Scrollbars

A view whose breakpoint is mobile - `mobile` set, or `touch` with `mobile` not set, or a device
preset of a phone or tablet - or that is narrower than **768 CSS px** has no scrollbars that take
room in the layout, as on a phone: a 375 px wide breakpoint lays its page out across all 375 px.
A desktop view of 768 px or wider keeps the classic scrollbars of a desktop browser. The width
decides only about the scrollbars; the user agent, touch and the meta viewport stay as the
breakpoint sets them.

No screenshot of any view shows a scrollbar - see [Screenshots](screenshots#long-pages).

## Toolbar

The emulation buttons in the toolbar act on the **active view** and show its current state:
light colour scheme, dark colour scheme, reduced motion, and reset to the breakpoint.
**Shift-click** any of them to apply it to **every view**. The sun and moon are the **page colour
scheme**: they change what the pages see as `prefers-color-scheme`, not rBrowser's own theme,
which is set in the main menu and the settings ([Theme or page colour scheme](toolbar#theme-or-page-colour-scheme)).

## Keys and MCP

| Keys | Command | What it does |
| --- | --- | --- |
| `⌘ V C` | `emulation.toggle_color_scheme` | Switches the active view between light and dark |
| `⌘ V M` | `emulation.toggle_reduced_motion` | Switches reduced motion for the active view |
| `⌘ V R` | `emulation.reset_view` | Drops the live changes: the view goes back to its breakpoint |
| `⌘ V E` | `emulation.set` | From the keyboard: opens **Settings › Emulation** |
| `⌘ V .` | `emulation.toggle_dir` | Switches the active view's page between left to right and right to left |
| `⌘ O Y` | `overlays.pseudo_locale` | Switches the [pseudo-localisation](#text-direction-and-pseudo-localisation) of the active view's page |
| `⌘ S T` | `emulation.clock` | Sets the [clock](#clock-and-animations) of every view, or the real time again |
| `⌘ O J` | `overlays.animations` | Steps the [animation rate](#clock-and-animations) of every view: stopped, 10 %, 25 %, 100 % |

`⌘` is the leader `Ctrl+Shift+Space` (see [Keyboard shortcuts](keyboard-shortcuts)).

The emulation commands are covered by the MCP tool `emulation_set`, the pseudo-localisation by
`pseudo_locale`. It takes `target` (`"all"` or a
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

## Clock and animations

Pages that show dates - a calendar, a countdown, "3 days ago" - and animations look the same in
every breakpoint and every time only when the clock and the animations hold still. Both apply to
**every Chromium view at once**, so the views stay in sync.

**Clock** (`⌘ S T`): sets the date and time the pages read - `Date` and `Intl` date formatting -
to **Clock of the shortcut** (`emulation.clock.default`; empty for the moment you press it),
running at **Clock speed** (`emulation.clock.speed`: 0 holds it fixed, 1 is real time, up to
100). Pressed again while a clock runs, it gives the pages the real time back. A time without a
zone, such as `2026-12-24T10:00`, is the local time of each page, the emulated
[time zone](#location-time-zone-cpu-offline-and-print) included; with a zone or `Z` it is one
moment everywhere. Timers, `requestAnimationFrame` and `performance.now()` keep running in real
time. The clock is set before the page's own scripts run and holds over navigations and reloads.

**Animations** (`⌘ O J`): steps every view through **Animation rates of the shortcut**
(`emulation.animationRates`: stopped, 10 %, 25 %, 100 %); CSS animations, transitions and Web
Animations follow. Stopped animations move on by **Step** - **Animation step**
(`emulation.animationStepMs`, 100 ms) each time. The rate holds over navigations. A
[screenshot](screenshots#without-cookie-banners-and-animations) of a view whose animations
are stopped leaves them stopped.

While the clock or a rate is changed, the [activity bar](toolbar#activity-bar) has an entry
**Clock and animations** - "Clock stopped at ...", "Clock from ... at 2x", "animations at 10 %" -
with **Step**, **100 %** and **Real time** (`ui.activityBar.show.time`; off, the compact form in
the toolbar alone shows it). The page's context menu has both under **Emulation › Clock** and
**Emulation › Animations**, with the clock from the settings and the animation rates.

Firefox and WebKit views keep the real time and their animations; the status bar names them.

**MCP:** `clock_set` (`time`, `speed`, `reset`; one clock for every view) and `animations_set`
(`target`, the views - every view without one -, and `rate` or `stepMs`).

The settings are under **Settings › Emulation › Clock and animations**
([reference](settings#clock-and-animations)).

## Text direction and pseudo-localisation

An internationalisation stress test in every breakpoint, before the page is translated:

- **Text direction and language.** The fields `dir` and `lang` set `dir` and `lang` on the page's
  `<html>` element - per breakpoint in the config, for every breakpoint under **Settings ›
  Emulation › Text direction and pseudo-localisation** (`emulation.dir`, `emulation.lang`), or
  live with `emulation.set` and MCP `emulation_set { "fields": { "dir": "rtl", "lang": "ar" } }`.
  The change is live: the page is not reloaded and keeps its state; `null` gives the page its own
  values back. `⌘ V .` (`emulation.toggle_dir`) flips the active view to right to left and back.
- **Pseudo-localisation.** `⌘ O Y` (`overlays.pseudo_locale`) rewrites the page's texts the way a
  translation would stress them: longer (**Length factor**, `emulation.pseudoLocale.factor`,
  1.4 = 40 % longer, 1 to 3), with accented letters (**Accented letters**,
  `emulation.pseudoLocale.accents`, on), between the edge markers `[ ]`, and optionally right to
  left (**Right to left**, `emulation.pseudoLocale.rtl`, off). Buttons and menus that cut a text
  off, and text that skipped the translation, show at once. Form values, `<script>`, `<style>`,
  `<code>`, `<pre>`, `<textarea>`, `<kbd>`, `<samp>` and editable text stay as they are; text the
  page adds later is pseudo-localised too. Switching it off puts the original texts back without
  a reload.

Each view can have its own direction and pseudo-localisation: [sync](sync) finds the
element you click in every view, as it names elements by their original texts. The page's
context menu has both under **Emulation** - for the view you right-clicked or for all views.
MCP: `pseudo_locale { target, on, factor, accents, rtl }` (`on` is `true` without it). Both work
in Chromium views; a Firefox or WebKit view answers that it does not support them.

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
([Engines](engines#external-windows-in-the-cell)). The values come back after a reconnect of the view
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
