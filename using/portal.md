# Portal

Emulation is close, but it is not Safari on an iPhone, a real touch screen or the keyboard of a
tablet. The **portal** lets a phone or tablet in your network join the grid: it scans a QR code
once and from then on follows the active view - navigation, scrolling, clicks and form input -
while you work in rBrowser as usual.

## Off until you allow it

The portal makes your page reachable from your local network, so it is **off by default** and
needs two steps from you:

1. **Allow it**: **Settings › Security & Privacy › Portal and pairing › Portal**
   (`portal.enabled`). This only permits the portal; nothing listens yet.
2. **Start it**: `⌘ S P` (`portal.toggle`) or the **Portal** button in the toolbar starts it;
   `⌘ S P` or the button's **Stop portal** stops it again. `⌘ S Q` also starts it when it is not
   running.

`⌘` is the leader `Ctrl+Shift+Space`. **Any change to a portal setting** - switching it off, the
interface, the port, the pairing code lifetime or the device limit - stops a running portal, so the
new value applies at once; you start it again yourself.

**Only on a private address.** With **Portal interface** empty, the portal starts only when the
computer's address on the default route is a private LAN address: `10.x`, `172.16.x` to
`172.31.x`, `192.168.x`, `169.254.x` or `100.64.0.0/10`. On a public or VPN address it does not
start and a message asks you to set **Portal interface** to the address you mean.

An AI agent can neither switch `portal.enabled` on, nor start the portal, nor see a pairing code
(see [MCP](#for-ai-agents)).

## Pair a device

| Keys | Command | What it does |
| --- | --- | --- |
| `⌘ S P` | `portal.toggle` | Start or stop the portal |
| `⌘ S Q` | `portal.show_qr` | Show a new pairing QR code (the previous one stops working) |
| `⌘ S D` | `portal.disconnect` | Disconnect every paired device |
| `⌘ S O` | `portal.add_asset_origin` | Add the local origin the portal offered first to the shown environment's `assetOrigins` ([below](#styles-and-scripts-from-a-dev-server)) |
| `⌘ P D` | `portal.devices` | Open the **Portal** panel with the code and the device list |

The **Portal** button in the toolbar does the same with the mouse: off, a click starts the portal
with a QR code; on, it shows the number of paired devices and its menu offers **Show QR code to
pair**, **Devices**, the paired devices under **Disconnect a device** (one device, or **All
devices**) and **Stop portal** ([Toolbar](toolbar)).

1. Start the portal. A notice names the address it listens on, `http://<lan-ip>:<port>`.
2. Open the **Portal** panel (`⌘ P D`) and scan its **QR code** with the device's camera.
3. The device opens the page the active view shows and follows the grid from then on.

The QR code holds a **one-time pairing code**: it works once and expires after
**Pairing code lifetime** (`portal.pairingTtlSec`, 300 s). The device swaps it for a cookie of
its own; a second scan of the same code, an expired code or a device without the cookie gets a
page that says why, never your site. Five failed attempts a minute from one address are refused.
**New QR code** in the panel, or `⌘ S Q`, makes a fresh one for the next device. The pairing
page itself goes on to your site; if the scanner app only shows it, open the link in the
device's browser - the cookie belongs to that browser.

### Windows Firewall

The first time the portal starts, Windows may ask whether rBrowser may accept connections. Allow
it for **Private networks** only - your home or office network - and leave **Public networks**
unticked. Without the rule the device cannot reach the portal. A **fixed port**
(`portal.port`) keeps the rule valid across starts; without it the portal takes a free port each
time. The ports of the [asset origins](#styles-and-scripts-from-a-dev-server) are always free
ports, chosen anew each time; **Portal port** does not apply to them.

## The device list

The **Portal** panel lists every paired device: its name (from the browser's user agent), its
address, when it was paired, its last contact, whether it is connected now, and how many events
it replayed, failed or skipped. A device that scanned the code but never came back with its cookie
reads **pairing not completed** and leaves the list after the pairing code lifetime. **Disconnect** at a device revokes its cookie at once: its
connections close - the dev server's live reload (Vite HMR), event streams and long polls it
reaches through the portal included - and its next request gets the "not paired" page. `⌘ S D`
disconnects every device. **Stop portal** ends every connection the same way; after the next
start every device pairs again.

At most **Most devices** (`portal.maxDevices`, 5) are paired at once. One address keeps at most 16
connections to the portal, and a page whose HTML takes longer than 30 seconds to arrive times out;
a page the server cuts short answers 502.

## What follows on the device, and what does not

A device has no DevTools connection, so it replays by **script**, not by real input:

| Follows | Does not follow |
| --- | --- |
| Navigation of the active view | Hover (there is no real `:hover` by script) |
| Scrolling, by the same anchor as [scroll sync](sync) | Key presses (typed text arrives as input instead) |
| Clicks (`element.click()`) | The context menu |
| Text fields, selects, checkboxes, radio buttons and other form fields | A form submit itself (the device follows the navigation it causes) |
| Focus, while [focus sync](sync) is on | **Password fields - never sent**: the portal speaks plain HTTP in your network |

What is switched off in [Sync](sync) - sync as a whole, or one kind of event - does not reach
the devices either. The panel counts what a device could not replay as *skipped*.

The device always shows the page of the **active view**. It sees only your project's own pages:
the portal forwards to the `http` origins of the project's `startUrl` and environments, and to the
`assetOrigins` of the environment shown, nothing else. A view showing another site, or no page
yet, gives the device a page that says so.

## Styles and scripts from a dev server

Many projects serve the page from one local address and its styles and scripts from another - a
PHP or Laravel app on `http://localhost:8000` with its Vite dev server on `http://localhost:5173`.
The device cannot reach `localhost` of your computer, so list that second origin with the
environment: **Settings › Project › Environments**, the environment's **assetOrigins**:
`http://localhost:5173` (or `http://[::1]:5173`, as the page writes it). In
`.rbrowser/config.json`:

```json
"environments": [
  { "id": "local", "url": "http://localhost:8000",
    "assetOrigins": ["http://localhost:5173"] }
]
```

List the origin exactly as the page names it: `http://localhost:5173` and `http://127.0.0.1:5173`
are two origins for the portal, and a dev server often listens on one of them only.

Each entry is an `http` origin and nothing more: `http://host` or `http://host:port`, without a
path. While that environment is shown, the portal forwards each listed origin on a port of its own
on the same address. In every page, style sheet, script and JSON answer your servers send, the
portal points the page's own address (also when the environment lists no asset origins) and each
listed origin at the portal - also an API answer that names its images, also when it writes the
address with escaped slashes (`http:\/\/localhost:5173\/...`) or as HTML character references,
as a template engine escapes `src` and `srcset` attributes
(`http&#x3A;&#x2F;&#x2F;localhost&#x3A;5173&#x2F;...`, in hex or decimal) - each address keeps
its form -, and also an answer that streams
(a long poll, an event stream, a large bundle), which reaches the device as it comes. Such an
answer goes out `no-store`: the device fetches pages, style sheets, scripts and JSON answers anew
each time, never from its cache; images, fonts and media keep their caching. Module imports, fonts and the dev server's live
reload (Vite HMR) go the same way. If live reload does not connect on the device, the page still
loads; reload it by hand.

A page, style sheet, script or JSON answer that names a local origin (`localhost`, `127.0.0.1`,
`[::1]`) the portal does not forward - or a paired device that fails to load an image, a style
sheet, a script, a font or data from one - leaves one line in the log with that origin, and the
**status bar** offers to add it: "A portal page loads from http://localhost:5173, which the
portal does not forward, so its images, styles or scripts are missing on the device. You can add
it to the asset origins of the environment local. That makes this local server reachable from
every paired device - add it only if it is the page's own dev server." Its button **Add
http://localhost:5173 to the environment's asset origins** adds exactly that origin to the
`assetOrigins` of the environment shown (the first whose URL has the page's origin) - in
`config.local.json` when that file sets the environment's asset origins, otherwise in
`.rbrowser/config.json`; nothing else in the file changes - and the portal forwards it at once;
reload the page on the device. The notice links to the environments' setting as well. An origin
is offered once while an environment is shown, and again after the portal is started anew or
another environment was shown. `⌘ S O` adds the oldest origin offered and not added yet, and
says which. **Offer to add asset origins** (`portal.offerAssetOrigins`, on) switches the offer
off; the log line stays. rBrowser's own listeners - the portal, the MCP server and the CDP
proxy - are never offered.

The device itself reports what it could not load: the portal's script on the device names each
origin a resource of the page failed to come from - an image, a style sheet, a script, a video,
a `fetch` or an `XMLHttpRequest` - also when the address was built by a script, came from a JSON
answer, or from the device's cache, where the portal never sees it. Only the origin leaves the
device, never the path or the query, at most 16 per page. A local origin goes to the offer above.
Another origin (an address in your network, a `.test` name, an `https` address) leaves one line
in the log saying that the portal forwards only local `http` origins: the device has to reach
that server itself.

If an image is still missing on the device, the log names the address the device could not
reach: "the page's own origin reached a portal device unrewritten" means the address was built
by a script from parts or sits in an answer the portal does not rewrite (a compressed one, or
one that is not text); the line says how the page asked for it (`via=img`, `via=fetch`, ...).
A forwarded origin the page writes in a form the portal does not rewrite - a padded character
reference such as `&#x003A;`, or a default port written out (`:80`) - leaves one line in the log
saying that it reaches the device unrewritten.

## HTTPS environments

The portal serves plain HTTP in your network and forwards only to **`http`** environments, such as
a local dev server. When the active view shows an `https` environment the device gets a page that
explains this. Pages that need a secure context (service workers, some device APIs) lack those
APIs on the device.

## Present over the internet

The Portal panel's **Present over the internet** shows the page to someone outside your network:
after you agree that the traffic goes through a Cloudflare quick tunnel (no account, meant for
tests and demonstrations), rBrowser downloads `cloudflared` if needed and hands out one-time
links, with Copy and a QR code, that a customer opens in any browser to watch the page follow you.
The viewer controls nothing: their input never reaches the grid, and the dev server never sees
their messages. Hidden paths such as `/admin`, `/.env` and the dev servers' open-in-editor
endpoints answer 404 and never reach the dev server; one that begins with `.` or `__` is hidden in
every folder too (`/.git` also hides `/sub/.git`). **End presentation** (`⌘ S E`, or the
activity bar's End) disconnects every viewer and closes the tunnel. It is off by default under
Settings › Security & Privacy › Portal and pairing (**Present over the internet**,
`portal.presentation.enabled`); while it is off, the panel says so with **Open the setting**,
which opens the settings window at that field - switching it on stays your click. MCP can only
read its state and end it.

**Cloudflare, Inc. is a company in the USA**: the page and your viewers' IP addresses may be
processed outside the EU, under Cloudflare's terms. Present no real personal data. The tunnel
and the `cloudflared` download are listed in [Network connections](network-connections).

## Settings

Under **Settings › Security & Privacy › Portal and pairing** (user settings; MCP cannot change
any of them):

| Setting | Default | What it does |
| --- | --- | --- |
| **Portal** (`portal.enabled`) | off | Allows the portal; it still starts only by command |
| **Portal interface** (`portal.interface`) | empty | The IPv4 address of the network interface to listen on; empty takes the interface of the default route, and only when its address is private. Never every interface (`0.0.0.0`) |
| **Portal port** (`portal.port`) | empty | A fixed port; a free one at every start when empty |
| **Pairing code lifetime** (`portal.pairingTtlSec`) | 300 | Seconds a QR code stays valid (30 to 3600) |
| **Most devices** (`portal.maxDevices`) | 5 | Devices paired at once (1 to 20) |
| **Offer to add asset origins** (`portal.offerAssetOrigins`) | on | The status bar offers to add a local origin the portal does not forward; off, only the log names it |

## For AI agents

| Tool | What it does |
| --- | --- |
| `portal_stop` | Stops the portal; every device's connection ends |
| `portal_devices` | Whether the portal may run and runs, its address, the paired devices |
| `portal_disconnect` | Disconnects one device (`device`) or, without it, every device |

There is no tool to start the portal: opening a listener in your network is a person's decision,
made with `⌘ S P`. None of the tools answers a pairing code: pairing is always a person scanning
the code in the panel.
Adding an asset origin from the status bar writes the project config, so it is a person's click
too: `portal.add_asset_origin` has no MCP tool and an MCP client cannot run it.
See [MCP tools](mcp-tools).

## Security

- Off by default; started only by a person, never by MCP; one LAN address, never every interface,
  and without a set interface only a private one.
- The pairing code is 128 bits, works once, expires, and appears only in the panel - never in a
  log, a diagnostics ZIP or an MCP answer.
- The portal serves nothing of MCP, the CDP proxy or rBrowser's own interface, and refuses a
  foreign `Host`.
- Everyone in the network can reach the address, but only a paired device sees the page.
- The portal speaks **plain `http`**: the page and every form input of a device cross your
  network unencrypted, readable by anyone who can listen on it. Use a network you trust and test
  data. The device list holds each device's user agent name and IP address while the portal runs
  ([Data protection notes](data-protection#the-portal-plain-http-in-your-network)).
- Each asset origin gets its own port, which forwards only to that origin and only while the shown
  environment lists it. Module scripts and fonts from another port arrive without the device's
  cookie, so the portal also serves such a request (`GET` or `HEAD` only) from the address of a
  paired device, as long as that device is paired. List only the origins the page needs, and
  disconnect devices when done.
- An origin the portal offers to add is forwarded only after a person clicks the offer's button;
  the offer says that the local server becomes reachable from every paired device. A page and a
  paired device can make the bar offer any local port, so read the origin before you click. MCP
  cannot add it.
