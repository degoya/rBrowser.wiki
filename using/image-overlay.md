# Image overlay

Lay the design over the page - in every view at once, each view with **its own design**: the
mobile design over the mobile view, the desktop design over the desktop view. Opacity, blend
modes, invert, an offset and a split view are the same in every view.

## Put the designs into the project

Save the design exports in **`.rbrowser/designs/`** of your project, so the team shares them.
The panel's list and the nearest-width choice look at the files directly in that folder.

**Add design…** (`Ctrl+Shift+Space O N`, the panel's button, or the command palette) does it for
you: it opens the Windows file dialog, checks the image, copies it into `.rbrowser/designs/` and
shows it for the active view's breakpoint (a view without a breakpoint gets the nearest width).
It never overwrites a file: another `home.png` becomes `home (2).png` (`home-1440.png` becomes
`home (2)-1440.png`, so the width stays readable), and an image whose bytes are in the folder
already is only chosen, which the status bar says. A name Windows reserves for a device gets a
`_` (`CON.png` becomes `CON_.png`). A cancelled dialog says so, and nothing is added. Adding needs an open
project in a [trusted workspace](workspace-trust), because it writes into the project.
Dropping a file on the panel does not add it.

A design must be:

- **PNG, JPEG or WebP** (checked by the file's content, not its name),
- at most **8 MiB**,
- at most **16384 px** a side and 16 megapixels (export a very tall page at 1x rather than 2x).

A design outside `.rbrowser/designs/` is refused, and so is a file that breaks one of these
rules; the panel names the reason.

The overlay's own state (on/off, opacity, offset, the chosen designs) is kept in
`.rbrowser/out/image-overlay/state.json` and read and written **only in a trusted workspace**;
in an untrusted one the overlay starts from the page's own defaults. Each design version is cut
once into `.rbrowser/out/image-overlay/chunks/`, which the views then read piece by piece.

## Which design a view shows

1. **Per breakpoint:** the setting **Design per breakpoint** (`image-overlay.designs`, project or
   local scope) maps a breakpoint id to a design, named relative to `.rbrowser/`:

   ```json
   { "image-overlay": { "designs": { "mobile": "designs/mobile.png", "desktop": "designs/home-1440.png" } } }
   ```

   The panel's **Design per breakpoint** sets the same: one pick list per breakpoint with
   **Nearest width (automatic)** and every design by name, size and a small preview; a design
   that is set but no longer in the folder reads *(missing)*. With no design in the project yet,
   the panel explains where designs go and offers **Add design…**. The previews are kept in
   `.rbrowser/out/image-overlay/thumbs/`.
2. **Nearest width:** a breakpoint without an entry (and a free-size view) shows the design whose
   width is nearest to the view's: the width in the file name (`home-1440.png`), else the image's
   own width.

**`@2x` and `@3x` exports:** a design named `name@2x.png` or `name@3x.png` is shown at its CSS
size (its pixels divided by the scale), and a view prefers the export that matches its pixel
ratio. Switch this off with **Scale @2x and @3x exports** (`image-overlay.autoScaleDpr`): then every
design shows at one image pixel per CSS pixel.

## Controls

| Keys | Command |
| --- | --- |
| `Ctrl+Shift+Space O D` | Show or hide the design in every view |
| `Ctrl+Shift+Space O N` | Add design… |

The **Image overlay** panel (in the plugin panels, `Ctrl+Shift+Space X P`) works entirely from the
keyboard; its on/off choices are switches, opacity and the split position sliders, and the
library a grid of preview cards (a long name shortened, whole in its tooltip):

- **Show the design**, **Opacity** (0 to 100 %), **Blend mode** (normal, difference, multiply,
  screen, overlay, exclusion - with *difference* identical pixels turn black), **Invert**.
- **Position:** pinned to the page (scrolls with it) or fixed in the view.
- **Offset** in CSS px: focus **Move with the arrow keys** and press the arrows - 1 px, with
  **Shift** 10 px; **Reset offset**.
- **Split view:** the design on the left, the page on the right, with a handle in the page; every
  view takes the handle's position.
- **Reset to the shared settings** drops your own choices.

**Shared and personal:** the plugin's settings are the team's defaults; what you change in the
panel is kept in `.rbrowser/out/image-overlay/state.json` (out of Git) and wins until you reset.

## Settings

Under **DevTools & Debugging › Image overlay** ([reference](settings#image-overlay)):
design per breakpoint, opacity (50 %), blend mode (normal), invert, position (pinned to the page),
and scaling `@2x`/`@3x` exports (on).

## MCP

`imageoverlay_set` shows or hides the design and sets opacity, `blend`, `invert`, `anchor`,
`offset`, `split` and `designs` (per breakpoint; `null` removes an entry) for every view; `reset`
drops your own choices. It answers the state and each view's design; without arguments it only
answers. `imageoverlay_designs` lists the designs in `.rbrowser/designs/` with their size (or why
one is unusable) and whether one can be added. Adding a design opens a file dialog, so it has no
tool: copy the file into the folder and choose it with `imageoverlay_set`. See
[MCP tools](mcp-tools).

## Limits today

- Designs are added one at a time through the file dialog; dragging files onto the panel does not
  add them.
- Firefox and WebKit views show no design: the plugin's page script reaches Chromium views only.
