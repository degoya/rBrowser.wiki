# Accessibility

rBrowser's own interface - toolbar, status bar, activity bar, settings, command palette, the
panels' side bar, the canvas and every first-party plugin panel - targets WCAG 2.2 AA. Every
page, route, bar and setup wizard step of it and every first-party panel is tested automatically,
in the dark and the light theme, with axe-core's WCAG 2.2 A and AA rules and keyboard checks; the
shell's pages and the panels are also checked in Chromium for contrast and target size. A pass
with a screen reader (NVDA on Windows) is pending, so what the screen reader section below says
is built and tested, not yet confirmed with one. The pages you open are checked by the
[accessibility check](checks#accessibility-axe), not here.

## Keyboard

- Every control is reachable with **Tab** (or the arrow keys inside its group: tabs, radio
  groups, menus, the toolbar) and has a visible focus ring.
- Every command has a shortcut: the leader `Ctrl+Shift+Space` and one or two letters
  ([Keyboard shortcuts](keyboard-shortcuts)); a second `Ctrl+Shift+Space` opens the
  [command palette](command-palette), which reaches every command by name.
- **Esc** closes a bar, a dialog or the palette and puts the focus back where it was.
- No control holds the focus: Tab always moves on. While a modal dialog, a select or a menu is
  open, what it covers is out of reach of the keyboard and the mouse until it closes.
- Scrolling code views (the JSON panel, the config preview, the bug report and export previews)
  are Tab stops, so the arrow keys scroll them.

## Screen readers

- Every button, field and region has a name; icon-only buttons say what they do.
- The [activity bar](toolbar) says once, politely, which activities run when one starts or
  ends (a recording, a flow, a check run, out of sync) - never their ticking time.
- The status bar's messages are announced: errors at once, everything else politely.
- An error that appears on a page or a bar after you act - a sitemap search that failed, a
  refused start, a sign-in problem - is announced at once. When the sitemap start page's search
  fails or is cancelled, the focus moves to *Find the pages again*.
- The sign-in bar for a site's or a proxy's Basic auth is a form named by its question; a problem
  with the answer is announced and marks the field it is about. Your password manager may fill
  its user name and password.
- In the sitemap start page's page tree, a row says whether its pages are chosen (checked, not
  checked, partly); arrows move, Space chooses.
- Environments and out-of-sync views carry text beside their colour, so nothing depends on colour
  alone.

## Motion and size

- rBrowser follows the system's *reduce motion* choice (Windows: *Settings › Accessibility ›
  Visual effects › Animation effects*): transitions and spinners stop.
- The interface follows the system's display scaling (Windows: *Settings › System › Display ›
  Scale*).
- The interface grows with the Windows text size (*Settings › Accessibility › Text size*, 100 to
  225 %): the toolbar, status bar, label strips, breakpoint bars, settings, palette and panels.
  **Follow the Windows text size** (`ui.followWindowsTextSize`, on by default) switches it off
  ([Text size](settings-window#text-size)). The pages in the views keep their size. At
  200 % every control of the toolbar and the panels stays reachable; a toolbar row too narrow for
  its controls gives them to its overflow menu.
- The label strip above a view and the bars under it are smaller than 24 px at 100 % text size.
  Everything they offer is also in the main menu and the [command palette](command-palette),
  and `Ctrl+Shift+1` to `Ctrl+Shift+9` set the active view's breakpoint.
