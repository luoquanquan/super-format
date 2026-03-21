---
name: super-format
description: Use when user asks to convert, trim, compress video or audio files, extract audio from video, add watermarks, resize or rotate images, or when ffmpeg commands are needed for any media processing task
---

# super-format

## Overview

ffmpeg-powered media processing for video, audio, and image files. Use when handling any media conversion or manipulation task.

## ffmpeg Detection

```bash
ffmpeg -version
```

If missing, guide user to install:
- macOS: `brew install ffmpeg`
- Ubuntu/Debian: `sudo apt install ffmpeg`
- Windows: `winget install ffmpeg`

## Supported Operations

**Video:** convert, trim, compress, watermark, subtitle, extract-audio, batch
**Audio:** convert, trim, volume-adjust, batch
**Image:** convert, resize, rotate, watermark, batch

## Quick Reference

| Operation | One-liner |
|-----------|-----------|
| Convert video | `ffmpeg -i input.mp4 output.avi` |
| Trim video | `ffmpeg -i in.mp4 -ss HH:MM:SS -to HH:MM:SS -c copy out.mp4` |
| Extract audio | `ffmpeg -i in.mp4 -q:a 0 -map a out.mp3` |
| Compress video | `ffmpeg -i in.mp4 -c:v libx264 -crf 28 out.mp4` |
| Resize image | `ffmpeg -i in.jpg -vf scale=800:-1 out.jpg` |

Full command reference: see `ffmpeg-reference.md`
