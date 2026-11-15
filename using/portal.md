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
2. **Start it**: `⌘ S P` (`portal.toggle`) starts it, and stops it again. `⌘ S Q` also starts it
   when it is not running.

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
| `⌘ P D` | `portal.devices` | Open the **Portal** panel with the code and the device list |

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
time.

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
connections to the portal, and a page whose HTML takes longer than 30 seconds to arrive times out.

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
the portal forwards to the `http` origins of the project's `startUrl` and environments, nothing
else. A view showing another site, or no page yet, gives the device a page that says so.

## HTTPS environments

The portal serves plain HTTP in your network and forwards only to **`http`** environments, such as
a local dev server. When the active view shows an `https` environment the device gets a page that
explains this. Pages that need a secure context (service workers, some device APIs) lack those
APIs on the device.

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

## For AI agents

| Tool | What it does |
| --- | --- |
| `portal_stop` | Stops the portal; every device's connection ends |
| `portal_devices` | Whether the portal may run and runs, its address, the paired devices |
| `portal_disconnect` | Disconnects one device (`device`) or, without it, every device |

There is no tool to start the portal: opening a listener in your network is a person's decision,
made with `⌘ S P`. None of the tools answers a pairing code: pairing is always a person scanning
the code in the panel.
See [MCP tools](mcp-tools).

## Security

- Off by default; started only by a person, never by MCP; one LAN address, never every interface,
  and without a set interface only a private one.
- The pairing code is 128 bits, works once, expires, and appears only in the panel - never in a
  log, a diagnostics ZIP or an MCP answer.
- The portal serves nothing of MCP, the CDP proxy or rBrowser's own interface, and refuses a
  foreign `Host`.
- Everyone in the network can reach the address, but only a paired device sees the page.
