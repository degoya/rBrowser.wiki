# Accessibility

rBrowser's own interface - toolbar, status bar, activity bar, settings, command palette, the
panels' side bar and the canvas - is built to WCAG 2.2 AA. The pages you open are checked by the
[accessibility check](checks#accessibility-axe), not here.

## Keyboard

- Every control is reachable with **Tab** (or the arrow keys inside its group: tabs, radio
  groups, menus, the toolbar) and has a visible focus ring.
- Every command has a shortcut: the leader `Ctrl+Shift+Space` and one or two letters
  ([Keyboard shortcuts](keyboard-shortcuts)); a second `Ctrl+Shift+Space` opens the
  [command palette](command-palette), which reaches every command by name.
- **Esc** closes a bar, a dialog or the palette and puts the focus back where it was.
- Scrolling code views (the JSON panel, the config preview, the bug report and export previews)
  are Tab stops, so the arrow keys scroll them.

## Screen readers

- Every button, field and region has a name; icon-only buttons say what they do.
- The [activity bar](toolbar) says once, politely, which activities run when one starts or
  ends (a recording, a flow, a check run, out of sync) - never their ticking time.
- The status bar's messages are announced: errors at once, everything else politely.
- Environments and out-of-sync views carry text beside their colour, so nothing depends on colour
  alone.

## Motion and size

- rBrowser follows the system's *reduce motion* choice (Windows: *Settings › Accessibility ›
  Visual effects › Animation effects*): transitions and spinners stop.
- The interface follows the system's display scaling (Windows: *Settings › System › Display ›
  Scale*).
