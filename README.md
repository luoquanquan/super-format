[中文文档](./README.zh.md)

# super-format

ffmpeg-powered media processing skill for Claude Code. Convert, trim, compress, watermark, and batch-process video, audio, and image files — all from natural language.

## Prerequisites

ffmpeg must be installed:

| Platform | Command |
|----------|---------|
| macOS | `brew install ffmpeg` |
| Ubuntu/Debian | `sudo apt install ffmpeg` |
| Windows | `winget install ffmpeg` |

## Installation

```bash
/super-format install
```

Or install manually by copying the `skills/super-format/` directory into your Claude Code skills folder.

## Commands

### `/super-format`

Entry point. Shows available operations and routes to the right sub-command.

### `/super-format video`

Process video files.

| Operation | What it does | Required params |
|-----------|-------------|-----------------|
| `convert` | Change format/codec | input file, output format |
| `trim` | Cut a time range | input file, start time, end time |
| `compress` | Reduce file size | input file |
| `watermark` | Overlay an image | input file, watermark image |
| `subtitle` | Embed subtitles | input file, `.srt` file |
| `extract-audio` | Pull audio track | input file |
| `batch` | Run an operation on multiple files | directory or file list, operation |

**Examples:**

```
/super-format video convert input.mp4 output.avi
/super-format video trim input.mp4 00:00:30 00:01:00
/super-format video compress input.mp4
/super-format video extract-audio input.mp4
/super-format video watermark input.mp4 logo.png
```

### `/super-format audio`

Process audio files.

| Operation | What it does | Required params |
|-----------|-------------|-----------------|
| `convert` | Change format | input file, output format |
| `trim` | Cut a time range | input file, start time, end time |
| `volume` | Adjust volume level | input file, volume multiplier |
| `batch` | Run an operation on multiple files | directory or file list, operation |

**Examples:**

```
/super-format audio convert input.wav output.mp3
/super-format audio trim input.mp3 00:00:30 00:02:00
/super-format audio volume input.mp3 2.0
```

### `/super-format image`

Process image files.

| Operation | What it does | Required params |
|-----------|-------------|-----------------|
| `convert` | Change format | input file, output format |
| `resize` | Scale to target width | input file, width (height auto) |
| `rotate` | Rotate 90°, 180°, or 270° | input file, degrees |
| `watermark` | Overlay an image | input file, watermark image |
| `batch` | Run an operation on multiple files | directory or file list, operation |

**Examples:**

```
/super-format image convert input.png output.jpg
/super-format image resize input.jpg 800
/super-format image rotate input.jpg 90
/super-format image watermark input.jpg logo.png
```

## How It Works

Each command follows a consistent 6-step flow:

1. **Detect ffmpeg** — verifies ffmpeg is installed before doing anything
2. **Parse the request** — identifies operation, input file(s), and parameters
3. **Ask for missing info** — prompts for required params only; uses defaults for optional ones
4. **Preview the command** — shows the exact ffmpeg command and asks for confirmation
5. **Execute** — runs the command and shows output
6. **Report** — displays the output filename and file size

## Supported Formats

| Media | Formats |
|-------|---------|
| Video | mp4, avi, mkv, mov, wmv, flv, webm, 3gp |
| Audio | mp3, wav, aac, ogg, flac, m4a |
| Image | jpg, png, bmp, gif, tif, webp, ico |

## Author

**luoquanquan** — luo_quanquan@163.com
