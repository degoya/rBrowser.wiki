# Media formats

rBrowser's Chromium views come from the standard CEF distribution. That build carries only the
royalty-free audio and video codecs, so some videos and sounds do not play in the Chromium views.

## What plays

| Kind | Formats |
| --- | --- |
| Video | WebM with VP8, VP9 or AV1 |
| Audio | Opus and Vorbis (in WebM or Ogg), MP3, FLAC, WAV (PCM) |

## What does not play

| Format | Typical files |
| --- | --- |
| H.264 (AVC) video | most `.mp4` and `.m4v` files, `.mov` from phones and cameras |
| HEVC (H.265) video | `.mp4` and `.mov` from newer phones |
| AAC audio | the sound of most `.mp4` files, `.m4a`, `.aac` |
| Dolby AC-3 / E-AC-3 | the sound tracks of some films and streams |
| QuickTime | `.mov` |

A `<video>` with such a source stays black or shows only its poster image; the page gets
`MediaError` 4 (`MEDIA_ERR_SRC_NOT_SUPPORTED`), and
`canPlayType('video/mp4; codecs="avc1.42E01E"')` answers an empty string.

## Why

H.264, HEVC and AAC are patent-encumbered. Chrome licenses them; the standard CEF distribution
rBrowser ships does not include them. A [Firefox view](engines#firefox) is your installed
Firefox, which plays them with its own and the system's decoders, and so does a
[Safari view](engines#safari-macos) on a Mac.

## What rBrowser tells you

When a video or audio on the page fails on one of these formats, the status bar says which file
does not play and which format this build has no codec for - "clip.mp4 does not play here: this
build of rBrowser has no H.264. WebM video (VP9, AV1) and Opus audio play." - and its **Media
formats** button opens this page. It says so once per page and format while the window is open, however many views show
the page and however often it reloads. A WebM, Opus or other open format never brings a notice.

The [Findings panel](checks#run-the-checks) also gets an **Info** finding of the rule
`media.unsupported-format`: the page, the file (without its query) and the element that failed.
It follows **Rule overrides** and **Ignored findings** (`checks.rules`, `checks.ignore`) like every
rule, and it is part of the last run the findings export and MCP's `rbrowser://findings/latest`
read. It comes from browsing, not from a check run, so it is not written as a run under
`.rbrowser/out/checks/`. There is no setting for the notice.

## What to do

- Offer a WebM (VP9 or AV1, with Opus sound) next to the MP4, first in the list:

  ```html
  <video controls>
    <source src="clip.webm" type='video/webm; codecs="vp9, opus"'>
    <source src="clip.mp4" type="video/mp4">
  </video>
  ```

  Every current browser plays VP9 or AV1 and takes the first source it can play, so the views
  play the WebM and other browsers lose nothing.
- Check the H.264 playback itself in a Firefox view (`⌘ B E`, see [Engines](engines)).
- Convert a file with ffmpeg:
  `ffmpeg -i clip.mp4 -c:v libvpx-vp9 -crf 32 -b:v 0 -c:a libopus clip.webm`.

rBrowser's own [video recordings](video) are always WebM, so they play in the views.

## Your own CEF build

You can build the pinned CEF yourself with H.264, AAC and HEVC and let rBrowser run on it: see
[Own CEF runtime](own-cef-runtime). The notice stops by itself then, because rBrowser asks
the build what it plays before it names a format as missing.
