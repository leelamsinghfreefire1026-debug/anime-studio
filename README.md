# Anime Edit Studio

A free, Android-friendly, browser-based anime video editing MVP.

## Current alpha features
- Import multiple local video clips
- Reorder clips and set in/out trim points
- 16:9, 9:16 and square canvas
- Motion presets: push-in, shake, pan and pulse
- Anime overlays: glow tint, speed lines, particles, impact flash and vignette
- Add a music/voice track with start offset and volume
- Export a locally rendered WebM file using Canvas Capture + MediaRecorder
- PWA shell for installation where supported

## Important limitations
- This is an early MVP, not a full CapCut replacement.
- WebM export is implemented first; MP4 export is not yet included.
- Audio track is supported; source-video audio mixing and multi-track audio are future work.
- Rendering performance depends on the Android device and browser. Start with short clips at 540p or 720p.
- Files are processed in the browser session and are not uploaded to a server.

## Run on Android
1. Enable GitHub Pages for this repository: Settings > Pages > Deploy from a branch > main > root folder > Save.
2. Open the published Pages URL in Chrome on Android.
3. Use Add to Home screen / Install app if Chrome offers it.
4. Import short clips, arrange them, choose effects, add audio, then Export video.

## Project structure
- index.html — editing app
- manifest.webmanifest — PWA metadata
- sw.js — app-shell caching
- legacy-animation.html — preserved previous animation experiment

## License
Personal project. Add a license before redistributing third-party assets or code.
