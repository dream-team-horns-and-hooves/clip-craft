# ClipCraft

A video editor that runs entirely in the browser. Files are decoded, edited and encoded on your machine; nothing is uploaded to a server.

![ClipCraft: two clips on the timeline with an image overlay](docs/screenshot.jpg)

This is the final version of our team study project, built in autumn 2023. It brings together the video engine from [core](https://github.com/dream-team-horns-and-hooves/core) and the interface that started in [client](https://github.com/dream-team-horns-and-hooves/client).

## Features

- Import several MP4 files and play them one after another
- Click a clip on the timeline to preview that frame
- Hide a clip; the rest of the timeline shifts to close the gap
- Apply a filter to each clip: grayscale, sepia, invert, brighten or darken
- Put a PNG or JPEG over a clip, in any corner or in the center
- Export to MP4 (H.264, 30 fps) in 1080p, 720p or 480p

## How it works

Video processing runs in a Web Worker, so the interface stays responsive.

```mermaid
flowchart LR
  A[MP4 file] --> B[mp4box<br>demuxing] --> C[WebCodecs<br>decoding] --> D[OffscreenCanvas<br>frame, image, filter]
  D --> E[Preview]
  D --> F[WebCodecs<br>encoding] --> G[mp4-muxer] --> H[MP4 file]
```

| Folder | What is inside |
|---|---|
| `src/core/multimedia-controller` | API the interface uses to talk to the worker |
| `src/core/engine` | Playback, seeking, clip order, preview rendering |
| `src/core/demuxer`, `src/core/decoder` | Reading MP4 and decoding it with WebCodecs |
| `src/core/builder`, `src/core/encoder`, `src/core/muxer` | Export to MP4 |
| `src/client` | Interface: Preact and Preact Signals |

**Stack:** TypeScript, Preact, WebCodecs, Web Workers, OffscreenCanvas, mp4box, mp4-muxer, webpack.

## Getting started

You need Node.js 18 and a browser with WebCodecs support, such as Chrome or Edge.

```bash
npm install
npm run serve
```

To build into `dist/`:

```bash
npm run build:prod
```

## Known limitations

- No sound, in the preview or in the exported file
- Only the first export works; reload the page before exporting again
- Clips that are not 16:9 are stretched and cropped
- Exported video has a "Clip Craft" watermark that cannot be turned off
- The trim, text, copy and delete buttons are placeholders

## Team

[CptMerkury](https://github.com/CptMerkury), [BehemothOz](https://github.com/BehemothOz), [SergeyKrasnolobov](https://github.com/SergeyKrasnolobov), [Misinin](https://github.com/Misinin)
