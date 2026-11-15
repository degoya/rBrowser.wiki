# Video recording

A screenshot cannot show a menu that jerks open in one breakpoint or a sticky header that jumps.
A video can: rBrowser records one view or all of them at once, one file per view, each at the
view's emulated size and pixel ratio.

## Record

| Keys | Command | What it does |
| --- | --- | --- |
| `⌘ C V` | `capture.video.toggle` | Records the active view; again stops |
| `⌘ C W` | `capture.video.toggle_all` | Records every view; again stops |

`⌘` is the leader `Ctrl+Shift+Space` (see [Keyboard shortcuts](keyboard-shortcuts)).
All views start and stop together. A recording stops by itself after **Longest recording**
(5 minutes by default) and writes its files completely.

The [page's context menu](grid-and-views#the-pages-context-menu) has the same under
**Video ›**, for the view you right-clicked: **Record this view** / **Stop recording** and
**Record all views** / **Stop recording (all views)**. One recording runs at a time, so while
another view records, *Record this view* is disabled.

Only **Chromium views** are recorded; a Firefox or WebKit view is named in the notice and left
out. There is no sound and no mouse pointer, and every view is a file of its own - no combined
grid video.

## Where the files go

`.rbrowser/out/video/<date-time>/<breakpoint>.mp4` (or `.webm`), one folder per recording. The
notice line names the folder when the files are written.

## ffmpeg

rBrowser does not ship a video encoder. It uses **ffmpeg**, which it downloads **only when you ask
for it**:

1. The first recording without ffmpeg does not start; the notice says what is needed - the
   version, the size (about 170 MB), the licence, where it comes from and where its source code
   is. **Nothing is downloaded before you run the next step.**
2. Run **Video: download ffmpeg** (`⌘ X F`). rBrowser downloads the pinned version, checks its
   size and SHA-256, and only then puts it in place; a file that does not match is deleted and
   nothing is installed.
3. Start the recording again.

The download goes to `%LOCALAPPDATA%\rBrowser\tools\ffmpeg\<version>\`, outside every project.
**Video: remove the downloaded ffmpeg** (`⌘ X G`) deletes it again. Neither command is available
over MCP: downloading or removing a program is your decision.

**Licence.** The downloaded build is an **LGPL** build of ffmpeg (LGPL-3.0-or-later, built without
the GPL or non-free parts), from the [BtbN FFmpeg builds](https://github.com/BtbN/FFmpeg-Builds).
Its licence text is installed beside it, and the notice names the address of its source code.
rBrowser refuses a downloaded build that is not LGPL. MP4 files are encoded with Windows Media
Foundation's H.264 encoder, WebM files with VP9 - never with the GPL `libx264`.

**Own ffmpeg.** **Own ffmpeg** (`tools.ffmpegPath`) takes the absolute path of an ffmpeg you
installed yourself; rBrowser then downloads nothing. Only your user settings can set it, never a
project.

## Settings

Under **Settings › Capture › Video** ([reference](settings#video)):

| Setting | Default | What it does |
| --- | --- | --- |
| **Video format** (`capture.video.format`) | `mp4` | `mp4` (H.264) or `webm` (VP9) |
| **Frames per second** (`capture.video.fps`) | 30 | 1 to 60; a frame the page did not repaint is repeated, so the video keeps the real length |
| **Longest recording** (`capture.video.maxDurationSec`) | 300 | Seconds until a recording stops by itself (1 to 3600) |
| **Video quality** (`capture.video.quality`) | 80 | 1 to 100; higher gives larger files |
| **Own ffmpeg** (`tools.ffmpegPath`) | empty | Your own ffmpeg; user settings only |

The first four can be set for the project, locally or for you; the project's value wins.

## For AI agents

`record_video` takes `action`:

- `start` with `target` (`"all"` by default, a view id or a breakpoint id) - answers the views, the
  folder and the longest duration;
- `stop` - answers each file's path, frames and seconds, or its error;
- `status` - whether a recording runs, the ffmpeg in use and the last result.

Without ffmpeg, `start` answers `video.ffmpeg_missing` and points to the download command in
rBrowser. See [MCP tools](mcp-tools).
