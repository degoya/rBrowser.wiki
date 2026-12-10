# Video recording

A screenshot cannot show a menu that jerks open in one breakpoint or a sticky header that jumps.
A video can: rBrowser records one view or all of them at once, one file per view, each at the
size of the viewport the view shows - its breakpoint's width and the height its cell gives it -
and the breakpoint's pixel ratio.

## Record

| Keys | Command | What it does |
| --- | --- | --- |
| `⌘ C V` | `capture.video.toggle` | Records the active view; again stops |
| `⌘ C W` | `capture.video.toggle_all` | Records every view; again stops |
| `⌘ C Z` | `capture.video.pause` | Pauses the running recording; again resumes |

`⌘` is the leader `Ctrl+Shift+Space` (see [Keyboard shortcuts](keyboard-shortcuts)).
All views start and stop together. A recording stops by itself after **Longest recording**
(5 minutes by default) and writes its files completely. **Pause** - in the activity bar, the Video
menu or `⌘ C Z` (MCP `record_video` with `pause`/`resume`) - leaves the paused time out of every
file, and the longest recording counts recorded time only.

The [page's context menu](grid-and-views#the-pages-context-menu) has the same under
**Capture › Video ›**, for the view you right-clicked: **Record this view** / **Stop recording** and
**Record all views** / **Stop recording (all views)**. One recording runs at a time, so while
another view records, *Record this view* is disabled.

Only **Chromium views** are recorded; a Firefox or WebKit view is named in the notice and left
out. There is no sound and no mouse pointer, and every view is a file of its own - no combined
grid video.

A view shown smaller than 100 % - a zoomed-out canvas or a grid cell that fits the page - is
recorded at its full size all the same; the views on screen are left as they are. The video has
the detail the view paints, though: at a small zoom the picture is scaled up and softer. For the
sharpest video, show the view at 100 % while recording.

## Where the files go

`.rbrowser/out/video/<date-time>/<breakpoint>.webm`, one folder per recording, named by the local
time it started, daylight saving time included (UTC with **Time in file names**,
`ui.fileNameTime`, Settings › General › Language). The notice line names the folder when the
files are written. Recordings are always **WebM** - it plays in the
Videos panel and in every browser, on Windows, Linux and macOS. To give a recording to someone
whose player wants MP4 (QuickTime, PowerPoint, some messengers), export it in the Videos panel
(see [Sharing a recording as MP4](#sharing-a-recording-as-mp4)).

Every video - recordings, MP4 exports and WebM conversions - is a standard stream (limited
colour range, BT.709, square pixels), which the players and hardware decoders of every system
take.

Beside each video ffmpeg writes its **poster**, `<breakpoint>.jpg`: the video's first frame, at
most 640 pixels wide. The Videos panel shows it before the video plays. A poster goes with its
video when the video is deleted.

## Smooth views while recording

Recording several views must not make them stutter, so rBrowser keeps the encoders out of their
way:

- every ffmpeg rBrowser starts for video runs **below rBrowser's own priority** (Windows: below
  normal; Linux and macOS: `nice`);
- the encoders of one recording share **at most half of the processor's logical cores** between
  them;
- a frame an encoder cannot take in time is **left out** (the frame before it stays on screen a
  little longer) instead of holding the page. `record_video stop` names how many frames each view
  left out (`dropped`); it is 0 on a machine with time to spare.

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
rBrowser refuses a downloaded build that is not LGPL. Recordings are encoded with VP9
(`libvpx-vp9`); an ffmpeg of your own without VP9 records VP8 (`libvpx`), and one with neither
says so before the recording starts. MP4 exports use the platform's H.264 encoder (Windows Media
Foundation `h264_mf`, macOS VideoToolbox `h264_videotoolbox`) - never the GPL `libx264`.

**Own ffmpeg.** **Own ffmpeg** (`tools.ffmpegPath`) takes the absolute path of an ffmpeg you
installed yourself; rBrowser then downloads nothing. Only your user settings can set it, never a
project.

## Watching recordings: the Videos panel

Every recording lands in `.rbrowser/out/video/<date-time>/`, one file per view
(`mobile.webm`, `desktop.webm`, ...). The **Videos** panel shows them without leaving rBrowser.

**Open it:** `Ctrl+Shift+Space C T` ("Video: show the recorded videos"), the main menu `≡` ›
Capture › Video, the Video button's arrow menu, the page menu's Panels › Videos, the command
palette, or the Videos entry in the panels' side bar. It opens where your panels are - in their
own window or docked beside the views; docked panels folded to their icon rail open at their
size.

**What you see**

- The recordings rBrowser made in the open project, grouped by day, newest first by when each
  was made (videos that came with the repository, or were changed after recording, are not
  shown); each named by its time and the number of views it holds, with its poster - the first
  frame of its first view. A recording still running is listed once you stop it
  (`Ctrl+Shift+Space C W` or `C V`).
- Nothing plays or loads until you choose a recording; then all its views stand side by side,
  each with its breakpoint, length and file size (in decimal units, `1.5 MB`, as every panel
  writes sizes). Each view shows its poster (the first frame)
  in a frame of the video's own shape; the poster fills the frame and gives way to the video
  once it has a picture. The frame is never taller than about 60 % of the panel. A recording
  without a poster shows none; converting an MP4 writes one.
- rBrowser streams a video from the recording. If its player cannot stream one, rBrowser loads
  that video whole into memory once and plays it from there; the status bar says so once for
  that video. At most 512 MiB (`536.9 MB`) per recording are held in memory; they are released
  when you pick another recording or close the panel. A larger video says so under it - show it in the
  folder to watch it. MP4 files are never loaded this way.
- A video that still cannot play says why under its player - Chromium's reason, for example
  `DEMUXER_ERROR_COULD_NOT_OPEN: ...` or `PIPELINE_ERROR_NETWORK` - and once in the status bar.
  An MP4 (see [MP4 recordings](#mp4-recordings)) says that rBrowser's built-in Chromium cannot
  decode it and how to convert it.

**Playing**

- One **Play/Pause**, one **position** slider and one **speed** (0.25x to 2x) drive all views of
  the recording together; a view that falls behind is pulled back to the others. A shorter view
  stops at its end while the others go on.
- *Play recordings when chosen* (`capture.video.autoplay`) starts a recording as soon as you
  choose it.

**Actions**

- **Show in folder** - the recording's folder, or one file, in Explorer.
- **Copy path** - the file's full path to the clipboard.
- **Delete** - a whole recording or one view. rBrowser asks first and says how many videos go;
  other files in the folder stay. A running recording cannot be deleted.

**Sharing a recording as MP4**

Each view of a recording has **Export as MP4** (the share icon). rBrowser makes
`<breakpoint>.mp4` beside the WebM in the background: one export at a time (others wait in
line), at low priority, so the views stay fluid. The status bar says when it starts, at each
quarter and when the MP4 is ready; the view shows how far it is. The MP4 is then listed under its
WebM with its own **Show in folder**, **Copy path** and **Delete**. Deleting the whole recording
deletes the MP4 too.

- **Windows** uses Windows Media Foundation's H.264 encoder, **macOS** VideoToolbox.
- **Linux**: the LGPL ffmpeg has no H.264 encoder, so the panel offers no MP4 export and says why
  in one line. Share the WebM - every browser plays it.

**MP4 recordings**

An MP4 recording in the folder is one rBrowser's built-in Chromium cannot
play (it has no H.264 decoder, see [Media formats](media-formats)); the panel says so under
the video. **Convert to WebM** (the
refresh icon) makes `<breakpoint>.webm` beside it the same way - in the background, with the
progress in the status bar - and its poster where it has none. The MP4 stays; the view then plays
the WebM and lists the MP4 under it.

Closing rBrowser stops a running export or conversion and removes its half-written file; start it
again later.

**Keeping the folder small:** two settings delete old recordings after each new one (see
[Settings](#settings)); the recording just made, one still running and files rBrowser did not
record are never deleted by them.

**For agents (MCP):** `video_list` answers the recordings with their files, sizes and paths.
There is no MCP tool that deletes a recording - that is your decision in the panel; an agent
keeps the folder small through the two retention settings.

**Safety:** the panel plays the videos from rBrowser's own address
`rbrowser://video/<recording>/<file>`, which serves only recordings rBrowser made (it keeps a
list of them outside the project, with each file's size and time), only `mp4`/`webm` files and
their `jpg` posters in the open project's `.rbrowser/out/video/` folder, follows no link or
junction, and answers only rBrowser's own pages - never a website in a view or a plugin panel.
Exports and conversions are held to the same rules: only a video rBrowser recorded is converted,
the result is registered like the recordings, and a file already there is never overwritten.

**If a video does not play:** the rBrowser log keeps, for every video request, the recording,
the file name, the status, the range asked and answered and the length - never a path - and
every refused or unreadable request with its reason, and every playback failure the panel
reported, with the player's error code and Chromium's text. Save diagnostics
(`rbrowser.com diagnostics --out <dir>`) and send that ZIP when a recording does not play.

## Settings

Under **Settings › Capture › Video** ([reference](settings#video)):

| Setting | Default | What it does |
| --- | --- | --- |
| **Frames per second** (`capture.video.fps`) | 30 | 1 to 60; a frame the page did not repaint is repeated, so the video keeps the real length |
| **Longest recording** (`capture.video.maxDurationSec`) | 300 | Seconds until a recording stops by itself (1 to 3600) |
| **Video quality** (`capture.video.quality`) | 80 | 1 to 100; higher gives larger files |
| **Own ffmpeg** (`tools.ffmpegPath`) | empty | Your own ffmpeg; user settings only |
| **Keep recordings** (`capture.video.keepRecordings`) | 0 | After each recording only the newest this many are kept; 0 keeps all |
| **Keep days** (`capture.video.keepDays`) | 0 | After each recording, recordings older than this many days are deleted; 0 keeps all; with both set, either limit deletes |
| **Play recordings when chosen** (`capture.video.autoplay`) | off | The Videos panel plays a recording as soon as you choose it |

The first three can be set for the project, locally or for you; the project's value wins. For the
two retention limits the one that keeps more wins, so a checked-in project never deletes more than
you allow; without your own value a project's limit deletes nothing.

## For AI agents

`record_video` takes `action`:

- `start` with `target` (`"all"` by default, a view id or a breakpoint id) - answers the views, the
  folder, the codec (`vp9`, or `vp8` where the ffmpeg has no VP9) and the longest duration;
- `stop` - answers each file's path, frames, seconds and `dropped` (frames the encoder did not
  take in time, left out), or its error;
- `status` - whether a recording runs, the ffmpeg in use and the last result.

`video_list` also answers `mp4Export` (whether this platform can export MP4) and `conversions`
(exports and conversions waiting or running, with their percent). There is no MCP tool that
exports or converts: that is the person's way to share or watch a file; an agent works with the
WebM.

Without ffmpeg, `start` answers `video.ffmpeg_missing` and points to the download command in
rBrowser. See [MCP tools](mcp-tools).
