# Colour picker and text measure

A pipette that reads the **rendered pixel** - after images, gradients, opacity and filters, not
just the CSS value - the WCAG contrast of two colours, the page's palette, and the characters per
line of your text in every view.

| Keys | Command |
| --- | --- |
| `Ctrl+Shift+Space D I` | Pick a colour from the page (pipette) |
| `Ctrl+Shift+Space P I` | Show the colour picker panel |
| `Ctrl+Shift+Space D M` | Measure characters per line |

## Pipette

`Ctrl+Shift+Space D I` (or **Pick from the page** in the panel) turns the pointer into a pipette
with a loupe of the pixels around it. The button shows at once that it is on - pressed, reading
**Picking… Esc to stop** - and the status bar names the start, the colour you take and the
end. The pipette reads the view's
**window image**, so it works at every pixel ratio and the views do not flicker. Once per pick and
view - again after a resize or a change of pixel ratio - it finds two markers in that image to
learn where the page sits in it and at what scale, so the loupe shows the pixels around the
pointer at the right place. A window image at exactly the page's size and pixel ratio is read
directly; a scaled one is matched through four framed markers, and a scale that does not fit is
never taken. If the markers do not show, it waits a few frames and tries again, then says
"Cannot read *view* without flicker" in the status bar - with the reason - instead of switching
to a flickering read by itself:

- *its window image does not show where the page lies* - the markers were not found;
- *its image has more than 8 megapixels* - make the view smaller;
- *the browser gave no image of its window*.

Each names **Pipette reads: Clip** as the way out (the view then flickers).

**Pipette reads** (`color-picker.capture`, DevTools & Debugging › Colour picker & measuring):
`window` (the default) reads the view as it is shown, without flicker; `clip` reads a clip of the
page in the page's own colours, and the view flickers at every read.

**Display colours.** On a colour-managed display (a colour profile in Windows) the window image
holds the colours as your display shows them, which can differ a little from the page's CSS
colour. A value taken that way says so in the panel, with **Open the setting** beside it for
**Pipette reads**; `clip` takes the page's own colours.

At the start the loupe shows at the centre of the active view; the other views show it once the
pointer enters them. It takes one small screenshot where the pointer comes to rest, only in the
view the pointer is in, so the views do not flicker: while the pointer moves fast the loupe hides
briefly and comes back after a short rest. It shows the page as it was when the pointer came to
rest, so a hover effect or an animation under a resting pointer is not followed; scrolling,
resizing or zooming refreshes it.

- **Click** takes the pixel as the **foreground**, **Shift+click** as the **background**.
- **Arrow keys** move by one pixel (**Shift**: ten), **Enter** takes the pixel.
- **Esc** or a second click on **Pick from the page** ends the pipette in every view. Started
  with the shortcut, the button and the status bar show and end it the same way.

## The panel

`Ctrl+Shift+Space P I` opens the **Colour picker** panel. **Pick from the page** is the main action
in its header (pressed, reading **Picking… Esc to stop**, while the pipette is on); below it three
cards:

- **Colours and contrast:** foreground and background, each with a swatch, a field and every
  format - HEX, `rgb()`, `hsl()` and `oklch()` - with a copy icon; edit a colour in any CSS format, or **swap** the two. The
  **WCAG 2.x contrast ratio** shows **Pass** or **Fail** badges for AA and AAA, for normal and
  large text (24 px, or 18.66 px bold), in a table. A translucent foreground is blended over the background.
- **Palette of the active view:** **Read the palette** lists the page's computed text, background
  and border colours, near colours grouped, sorted by use. **Mark** outlines the elements using a
  colour in every view; **Clear marks** removes the outlines. Any entry can become the foreground
  or background.
- **Characters per line:** see below.

## Text measure

`Ctrl+Shift+Space D M` (or **Measure in every view** in the panel, or Enter in its **Elements
(CSS selector)** field) counts the characters per line of the elements matching **Elements to
measure** (default `p, li`) in every view. **Choose an
element** lets you click one element in a view instead (Esc cancels).

Per view the panel's table shows the lines, the **average** (a paragraph's short last line left out), the
**longest** line, the lines **over the limit**, and a rating: *too short* below 45, *comfortable*
from 45 to 75, *too long* above 75 characters. Lines longer than 80 characters (the WCAG 1.4.8
limit) are marked in the views.

## Settings

Under **DevTools & Debugging › Colour picker & measuring**
([reference](settings#colour-picker-measuring)): the default format (HEX) the loupe and
the panel show first, the loupe size (11 device pixels a side), the elements to measure, the
shortest and longest comfortable line (45, 75), the mark limit (80) and **Pipette reads**
(`window`, above).

## MCP

- `color_sample`: the rendered colour at a viewport point (`x`, `y` in CSS px) of a view, in every
  format, with the device pixel and the view's pixel ratio.
- `color_contrast`: the WCAG contrast of a `foreground` and a `background` (any CSS colour) with AA
  and AAA for normal and large text.
- `color_palette`: the page's colours by use; `mark` outlines the elements using the listed values,
  an empty list clears the outlines.
- `color_measure_text`: the characters per line for a `selector` in every view or one; `choose`
  lets a person click the element; `clear` removes the marks.

See [MCP tools](mcp-tools).

## Page scripts only while needed

The colour picker's scripts in the page - the pipette and its loupe, the element choice, the
line marks and the palette's marks - are in a view's documents only while one of these is shown
in some view. Once nothing of it is shown - the pipette ended (Esc, a click, or a second **Pick
from the page**), no element is being chosen, and the line marks and the palette's marks are
cleared - they leave every view, and new documents get none; the next pick, choice, measure or
mark brings them back into every view, the pages already loaded included. The plugin keeps what
is shown in `.rbrowser/out/color-picker/pages.json`; when it cannot read that file, or no project
is open, the scripts stay in every view.

## Limits today

- **Chromium views only:** the pipette does not start in Firefox and WebKit views, and a request
  for one answers "The colour picker reads Chromium views only for now.".
- The contrast is WCAG 2.x; APCA is not offered.
