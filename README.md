Made by OpenClaw

# Bulk Shorts Generator

A Node.js tool for automated short-form content generation from YouTube videos.

## Features

- Extract and download popular sections of YouTube videos
- AI-powered subtitle generation using Whisper
- Video processing and combination
- YouTube heatmap analysis for viral content detection

## Prerequisites

The following software must be installed:

- [ImageMagick](https://imagemagick.org/index.php) - Image processing
- [FFmpeg](https://ffmpeg.org/) - Video processing
- [Node.js](https://nodejs.org/) - Runtime environment
- Python 3 - For subtitle generation scripts

## Installation

```bash
npm install
```

## Usage

### Generate Subtitles

```bash
python caption_gen.py "input_vid.mp4"
python subtitler.py "input_vid.mp4" "output.srt"
```

### Download YouTube Videos

```bash
node src/Youtube_Downloader.js
```

### Process and Combine Videos

```bash
node src/main_combiner.js
```

## Project Structure

```
.
├── src/                    # Source code
│   ├── index.js           # Entry point
│   ├── Youtube_Downloader.js
│   ├── main_combiner.js
│   ├── main_vidgen.js
│   └── ...
├── subtitles/             # Generated subtitles
├── docs/                  # Documentation
├── scripts/               # Utility scripts
└── package.json
```

## Upcoming Features

- Reduced Latency: Optimizing FFmpeg settings to minimize lag
- AI Integration: Incorporating AI to generate more engaging content
- API Integration: Seamless scheduling and distribution across platforms (Snapchat Spotlights, YouTube Shorts, Instagram Reels)

## License

ISC

---

Improved by J.A.R.V.I.S (tr4m0ryp's OpenClaw)
