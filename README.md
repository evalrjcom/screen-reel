# screen-reel — ScreenReel v1.15.0

A lightweight, ScreenPal-style screen recorder and editor written in Rust and FLTK. It builds as a single binary for Linux and Windows.

- Records the full screen or a region, with the mouse cursor, the microphone and, optionally, system audio (what the computer plays) on its own track.
- A visual timeline lets you cut, insert freezes, freeze a selection, speed up a range (pitch-preserving audio), and re-record narration over any part.
- Mic polish: a warm CL 1B-style opto compressor and one-click loudness normalization (LUFS) so every track sits at the same level.
- **v1.15.0 (professional UI):** icons, flat controls, cleaner timeline, project facts in the status bar.
- **v1.14.0 (theme + mic):** light / dark theme (Theme button, Ctrl+Shift+L, remembered) and a live microphone level with a "no mic signal" warning on the recording bar.
- **v1.13.0 (workflow):** project browser with thumbnails, Ctrl+K command palette, recording presets, resizable timeline, interface size Ctrl +/-.
- **v1.12.0 (new look):** tabbed dock (Record / Edit / Audio / Annotate / Export), clickable welcome screen, hover buttons, F1 help, a bigger preview and timeline.
- **v1.11.1 (audit):** fixes a redaction leak (a frozen or sped-up frame could show a hidden area uncovered), unique temp-file names.
- **v1.11.0 (animated WebP):** the GIF export can now write animated WebP: full colour and usually several times smaller.
- **v1.10.0 (Black out):** a solid, irreversible redaction tool next to Blur and Pixelate; a plain click with any of them covers the whole screen.
- **v1.9.0 (shortcut captions):** optionally show keyboard shortcuts (Ctrl/Alt/Win combinations only, never typing) as on-screen captions; hide or delete them later in Effects.
- **v1.8.0 (GIF export):** export the selected range (or the whole timeline, up to 60 s) as an animated GIF with a clean two-pass palette; choose width and frame rate.
- **v1.7.0 (steadier Auto zoom):** the zoom camera uses a dead zone and eased motion, and the pointer always stays in the zoomed frame.
- **v1.6.0 (silence-cut presets):** Find dead air now has Tight / Natural / Long pauses / Audio-only presets with adjustable length, padding and threshold.
- **v1.5.0 (chapter markers):** press M to drop chapter markers while editing; they are exported as MKV/MOV/MP4 chapters and a YouTube-style `chapters.txt`.
- **v1.4.2 (efficiency release):** pipelined export (render the next second while writing the current one), a preview frame cache for scrubbing, allocation-free audio spill, CI on Node 24 actions.
- **v1.4.1 (audit release):** fixes a possible Stop hang with a stalled webcam, a Windows COM-apartment issue, clicks lost in sped-up parts or leaked from pauses, and failed MP4/MOV re-exports deleting the previous file; faster effect export and quieter autosave.
- **New in v1.4.0:** live voice FX while recording (noise reduction, gate, EQ, de-esser, compressor), auto-ducking, webcam picture-in-picture with background blur, click rings and cursor highlight, auto zoom that follows clicks and typing, annotations (text, arrows, blur/pixelate, steps, zoom), GPU MP4 export, autosave and crash recovery.
- Finds and removes dead air (silent, unchanging stretches), and compacts a project to reclaim disk space.
- Video is stored as MJPEG, so edits, audio-track swaps and MKV export never re-encode the video. Nothing is lost in quality, and export runs at disk speed.
- Exports to MKV (instant), MOV (lossless remux), MP4 (H.264, GPU-accelerated when available) or an animated GIF/WebP of a selected range. MOV, MP4, GIF and WebP need ffmpeg, which is found automatically in common install locations or can be located once from the app.

📖 Full user and developer guide: [README_screenreel_v1.15.0.md](README_screenreel_v1.15.0.md)

```sh
./build_screenreel_v1.15.0.sh native         # portable glibc build
./build_screenreel_v1.15.0.sh linux-static   # fully static musl build (podman/docker)
./build_screenreel_v1.15.0.sh windows        # static .exe (mingw-w64 cross)
```

CI (`.github/workflows/screenreel_v1.4.1.yml`) builds the static Linux binary and the Windows `.exe`. Pushing a `v*` tag publishes them as a GitHub release.
