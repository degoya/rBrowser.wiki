# Screenshot editor

Mark up a screenshot without leaving rBrowser: draw boxes and arrows, number the steps, black out
what nobody else should see, crop - and save the result beside your screenshots. The original is
never changed; the annotations are saved too, so you can reopen and change them later.

## Open it

| Keys | Command | What it does |
| --- | --- | --- |
| `⌘ C E` | `plugin.screenshot_editor.open_last` | Opens the newest screenshot in the editor |
| `⌘ C K` | `plugin.screenshot_editor.copy` | Copies the edited image to the clipboard, as the panel's **Copy to clipboard** button does |

`⌘` is the leader `Ctrl+Shift+Space` (see [Keyboard shortcuts](keyboard-shortcuts)).
Take a screenshot with `⌘ C S` first (see [Screenshots](screenshots)). The editor opens in the
[plugin panels window](devtools-panels#where-the-panels-open) like every other panel, and
keeps unsaved annotations while you switch to another panel and back; its **Image** list offers every PNG below `.rbrowser/out/`, grouped by
folder so a screenshot run's breakpoints stand together, newest screenshots first - pick one (typing
a name's start jumps to it) and press **Open**. Only images below `.rbrowser/out/` can be opened. An image
whose saved annotations are larger than the editor takes (64 KiB) opens without them, with a
note; saving it then replaces them. An error the editor gets from rBrowser reads as a sentence.

## Tools

| Key | Tool | What it draws |
| --- | --- | --- |
| `R` | Rectangle | A frame, or with **Filled rectangle** a solid bar |
| `A` | Arrow | An arrow from the first point to the second |
| `L` | Line | A straight line |
| `F` | Freehand | A stroke following the mouse |
| `T` | Text | A text at a point (Enter adds it, Escape cancels) |
| `M` | Number | A numbered marker; the numbers count up |
| `H` | Highlight | A translucent marker over an area |
| `B` | Redact | Hides an area: **Pixelate**, **Blur** or **Black bar**, with a **Block size** |
| `C` | Crop | Cuts the image to an area |

The editor has two rows above the image: the image's actions in groups (open, undo and redo,
discard, copy, save), then the tools as one toolbar of icons, the chosen one pressed, with the
chosen tool's options beside them: **Colour** as a button that opens eight swatches (Red, Orange,
Yellow, Green, Blue, Purple, Black, White - reachable by keyboard) and a colour picker for any
other colour by mouse, **Line width** and **Text size** as sliders, **Filled rectangle** as a
switch and the redaction kind as a choice. Every tooltip names the button's key. The zoom sits by
the status line. **Escape** that closes the colour popover only closes it; it discards nothing.

The tool keys work only inside the editor; they take no key away from the page or the rest of
rBrowser. **Colour**, **Line width** and **Text size** apply to the next annotation. The
**Annotations** list shows what you drew; **Remove** takes one away.

**Crop.** Drag a frame on the image and adjust it by its eight handles; its size shows beside it.
**Apply crop** (Enter) or **Cancel** (Escape) sit at the frame. A crop is undoable with `Ctrl+Z`,
**Remove crop** takes it away, and the original file never changes. Applying the same frame again
changes nothing, and the zoom you chose stays after a crop. In the crop tool **Escape** first drops
a changed frame, then discards unsaved changes, then leaves the tool.

Everything works from the keyboard: the arrow keys move the cursor (with Shift 10 px), **Enter**
sets the first point and **Enter** again the second, **Escape** cancels. `Ctrl+Z` undoes and
`Ctrl+Y` redoes (100 steps), `Ctrl+S` saves, `+` and `-` zoom, `0` fits the image, and
**Ctrl + mouse wheel** zooms the image around the pointer. With nothing
to cancel, **Escape** discards unsaved changes, as **Discard changes** does; opening another image
over unsaved changes asks you to press **Open** a second time.

**Copy to clipboard** puts the edited image, annotations and redactions included, on the
clipboard as a PNG, ready to paste into a ticket or a chat (a very large image at its preview's
size, see [Large images](#large-images)). Plugin panels may write to the
clipboard, never read from it.

**Redaction is real.** Pixelated, blurred and blacked-out areas are rendered into the pixels of
the saved image - the blur is computed from the mosaic only, so the original cannot be recovered
from it - and the saved file carries no metadata.

## Where the files go

Saving writes two files below `.rbrowser/out/screenshot-editor/`, in the same folders as the
original below `.rbrowser/out/`:

- `<name>.edited.png` (or `.jpg` with the JPEG format) - the edited image;
- `<name>.annotations.json` - the annotations. Opening the original again loads them.

A screenshot `.rbrowser/out/screenshots/2026-11-12/mobile.png` gives
`.rbrowser/out/screenshot-editor/screenshots/2026-11-12/mobile.edited.png`.

## Large images

The editor opens every image a screenshot writes, a long full-page capture included: up to
65535 px a side and 256 megapixels. An image over that limit does not open; the message names
the image's size and the limit. An interlaced PNG opens up to 25 megapixels; save a larger one
again without interlacing.

An image over 16384 px a side or 25 megapixels in all (or one whose PNG is too large for the
panel) is shown as a preview, scaled down by a whole factor - 1:2, 1:3 or 1:4 - so it stays
fluid; the status line says so ("shown at 1:2; it is saved at its full size"). You annotate,
redact and crop the preview as usual, and the annotations stay in the image's own pixels:

- **Save** and the export render the original at full resolution, the annotations and
  redactions in their places.
- **Zooming in** past the preview's resolution shows the visible part at full resolution: the
  panel loads it as tiles of the original, the redactions as they will be saved.
- **Copy to clipboard** copies at full resolution when the crop (or the whole image) fits 16384 px
  a side and 25 megapixels; a larger one goes to the clipboard at the preview's resolution, and
  the status line says so. For the full size of such an image, save and copy the saved file.

## Settings

Under **Settings › Capture › Screenshot editor** ([reference](settings#screenshot-editor)):

| Setting | Default | What it does |
| --- | --- | --- |
| **Annotation colour** (`screenshot-editor.color`) | `#e53935` | The colour a new annotation starts with (user) |
| **Line width** (`screenshot-editor.strokeWidth`) | 4 | Rectangles, arrows, lines and freehand, in image pixels (user) |
| **Text size** (`screenshot-editor.fontSize`) | 20 | Texts and number markers, in image pixels (user) |
| **Redaction block size** (`screenshot-editor.redactBlock`) | 12 | Larger hides more |
| **Export format** (`screenshot-editor.format`) | `png` | `png` or `jpeg` |
| **JPEG quality** (`screenshot-editor.jpegQuality`) | 85 | 10 to 100 |

## For AI agents

- `shot_annotate` renders annotations onto an image without any UI: `image` (a PNG below
  `.rbrowser/out/`), `annotations` (`rect`, `arrow`, `line`, `freehand`, `text`, `marker`,
  `highlight`, `redact` with mode `pixelate`, `blur` or `black`, `crop`) and optionally `out`, a
  path below `.rbrowser/out/screenshot-editor/`. It answers the path; anything outside is refused
  before a file is written.
- `shot_list` lists the PNGs the editor opens; `shot_load` reads one in chunks with its size and
  saved annotations. Both tools take images up to 65535 px a side and 256 megapixels; for one
  over 16384 px a side or 25 megapixels `shot_load` sends the preview and its `scale`, while
  annotations stay in the image's own pixels. Such a preview's first answer says `regions: true`;
  `shot_load` with that answer's `hash` and a `region` (`left`, `top`, `right`, `bottom` in image
  pixels, at most 16384 a side and 25 megapixels) then sends that part at full resolution.

Opening the editor and copying are keyboard and panel actions only. See
[MCP tools](mcp-tools).

Text is drawn with an embedded subset of Noto Sans Mono Bold (SIL Open Font License 1.1).
