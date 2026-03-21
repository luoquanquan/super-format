# super-format Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build and publish a Claude Code plugin named `super-format` that wraps ffmpeg to provide video, audio, and image processing via slash commands and a reference skill.

**Architecture:** Three slash commands (`/super-format video|audio|image`) each follow a detect → parse → confirm → execute → report pipeline. A companion skill (`SKILL.md` + `ffmpeg-reference.md`) lets Claude answer ffmpeg questions without invoking a command. All files are Markdown; no runtime code is required.

**Tech Stack:** Claude Code plugin system (Markdown commands + skills), ffmpeg (runtime dependency, user-installed), plugin.json (marketplace metadata)

---

## File Map

| File | Responsibility |
|------|---------------|
| `.claude-plugin/plugin.json` | Plugin metadata for marketplace validation |
| `skills/super-format/SKILL.md` | Lightweight skill trigger + quick reference |
| `skills/super-format/ffmpeg-reference.md` | Full ffmpeg command reference (100+ lines) |
| `commands/video.md` | `/super-format video` command definition |
| `commands/audio.md` | `/super-format audio` command definition |
| `commands/image.md` | `/super-format image` command definition |

---

## Task 1: Plugin Scaffold + Metadata

**Files:**
- Create: `.claude-plugin/plugin.json`

- [ ] **Step 1: Create the plugin directory structure**

```bash
mkdir -p .claude-plugin commands skills/super-format
```

- [ ] **Step 2: Write plugin.json**

Create `.claude-plugin/plugin.json`:

```json
{
  "name": "super-format",
  "description": "ffmpeg-powered media processing: convert, trim, compress, extract audio, add watermarks, and more for video, audio, and image files",
  "author": {
    "name": "YOUR_NAME",
    "email": "YOUR_EMAIL"
  }
}
```

Replace `YOUR_NAME` and `YOUR_EMAIL` with your actual details.

- [ ] **Step 3: Verify structure**

```bash
find . -not -path './.git/*' -not -path './docs/*' | sort
```

Expected output:
```
.
./.claude-plugin
./.claude-plugin/plugin.json
./commands
./skills
./skills/super-format
```

- [ ] **Step 4: Commit**

```bash
git add .claude-plugin/
git commit -m "feat: add plugin scaffold and metadata"
```

---

## Task 2: ffmpeg Reference Manual

**Files:**
- Create: `skills/super-format/ffmpeg-reference.md`

This file is loaded on demand. It must be comprehensive enough that Claude can construct any of the supported operations without guessing flags.

- [ ] **Step 1: Write ffmpeg-reference.md**

Create `skills/super-format/ffmpeg-reference.md`:

````markdown
# ffmpeg Reference Manual

## Detection & Installation

```bash
# Check if ffmpeg is installed
ffmpeg -version
```

If not installed:
- **macOS:** `brew install ffmpeg`
- **Ubuntu/Debian:** `sudo apt install ffmpeg`
- **Windows:** `winget install ffmpeg` or download from https://ffmpeg.org/download.html

---

## Video Operations

### Format Conversion
```bash
# Basic conversion (ffmpeg infers codec from extension)
ffmpeg -i input.mp4 output.avi

# Force specific codec
ffmpeg -i input.mp4 -c:v libx264 -c:a aac output.mp4

# Common target formats: mp4, avi, mkv, mov, wmv, flv, webm, 3gp
```

### Trim (Time Range)
```bash
# Trim from start_time to end_time
ffmpeg -i input.mp4 -ss 00:01:30 -to 00:03:00 -c copy output.mp4

# Trim by duration (-t = duration, not end time)
ffmpeg -i input.mp4 -ss 00:01:30 -t 00:01:30 -c copy output.mp4

# Time format: HH:MM:SS or seconds (e.g., 90)
```

### Compress
```bash
# Reduce bitrate (lower = smaller file, lower quality)
ffmpeg -i input.mp4 -b:v 1M output.mp4

# CRF quality (18=high quality, 28=smaller file; default 23)
ffmpeg -i input.mp4 -c:v libx264 -crf 28 output.mp4

# Scale resolution (keep aspect ratio)
ffmpeg -i input.mp4 -vf scale=1280:720 output.mp4
ffmpeg -i input.mp4 -vf scale=1280:-1 output.mp4   # auto height
```

### Watermark (Image Overlay)
```bash
# Bottom-right corner
ffmpeg -i input.mp4 -i watermark.png \
  -filter_complex "overlay=W-w-10:H-h-10" output.mp4

# Top-left corner
ffmpeg -i input.mp4 -i watermark.png \
  -filter_complex "overlay=10:10" output.mp4
```

### Subtitle Embedding
```bash
# Burn subtitles into video (hardcoded)
ffmpeg -i input.mp4 -vf subtitles=subtitles.srt output.mp4

# Embed as soft subtitle track
ffmpeg -i input.mp4 -i subtitles.srt -c copy -c:s mov_text output.mp4
```

### Extract Audio from Video
```bash
# Extract as MP3
ffmpeg -i input.mp4 -q:a 0 -map a output.mp3

# Extract as AAC
ffmpeg -i input.mp4 -vn -c:a aac output.aac

# Extract as WAV (lossless)
ffmpeg -i input.mp4 -vn output.wav
```

### Batch Processing (Video)
```bash
# Convert all .mp4 in current directory to .avi
for f in *.mp4; do ffmpeg -i "$f" "${f%.mp4}.avi"; done

# With a custom operation (trim example)
for f in *.mp4; do
  ffmpeg -i "$f" -ss 00:00:10 -t 00:01:00 -c copy "trimmed_${f}"
done
```

---

## Audio Operations

### Format Conversion
```bash
# Common conversions
ffmpeg -i input.wav output.mp3
ffmpeg -i input.mp3 output.aac
ffmpeg -i input.ogg output.wav

# Control quality
ffmpeg -i input.wav -b:a 192k output.mp3   # bitrate
ffmpeg -i input.wav -q:a 2 output.mp3      # VBR quality (0-9, lower=better)
```

### Trim Audio
```bash
ffmpeg -i input.mp3 -ss 00:00:30 -to 00:02:00 -c copy output.mp3
ffmpeg -i input.mp3 -ss 30 -t 90 -c copy output.mp3   # in seconds
```

### Volume Adjustment
```bash
# Double the volume
ffmpeg -i input.mp3 -filter:a "volume=2.0" output.mp3

# Half the volume
ffmpeg -i input.mp3 -filter:a "volume=0.5" output.mp3

# Normalize to -3 dBFS
ffmpeg -i input.mp3 -filter:a "loudnorm=I=-16:TP=-3:LRA=11" output.mp3
```

### Batch Processing (Audio)
```bash
for f in *.wav; do ffmpeg -i "$f" "${f%.wav}.mp3"; done
```

---

## Image Operations

### Format Conversion
```bash
ffmpeg -i input.png output.jpg
ffmpeg -i input.jpg output.bmp
ffmpeg -i input.tif output.png

# Supported: jpg, jpeg, png, bmp, gif, tif, tga, ico, webp
```

### Resize
```bash
# Fixed dimensions
ffmpeg -i input.jpg -vf scale=800:600 output.jpg

# Keep aspect ratio (auto height)
ffmpeg -i input.jpg -vf scale=800:-1 output.jpg

# Keep aspect ratio (auto width)
ffmpeg -i input.jpg -vf scale=-1:600 output.jpg
```

### Rotate
```bash
# 90° clockwise
ffmpeg -i input.jpg -vf "transpose=1" output.jpg

# 90° counter-clockwise
ffmpeg -i input.jpg -vf "transpose=2" output.jpg

# 180°
ffmpeg -i input.jpg -vf "transpose=1,transpose=1" output.jpg
# or
ffmpeg -i input.jpg -vf "rotate=PI" output.jpg
```

### Watermark on Image
```bash
# Bottom-right
ffmpeg -i input.jpg -i watermark.png \
  -filter_complex "overlay=W-w-10:H-h-10" output.jpg
```

### Batch Processing (Image)
```bash
for f in *.png; do ffmpeg -i "$f" "${f%.png}.jpg"; done
```

---

## Common Flags Quick Reference

| Flag | Meaning | Example |
|------|---------|---------|
| `-i` | Input file | `-i input.mp4` |
| `-c copy` | Copy streams without re-encoding (fast) | `-c copy` |
| `-c:v` | Video codec | `-c:v libx264` |
| `-c:a` | Audio codec | `-c:a aac` |
| `-vn` | No video (audio only) | `-vn` |
| `-an` | No audio (video only) | `-an` |
| `-ss` | Start time | `-ss 00:01:30` |
| `-to` | End time | `-to 00:03:00` |
| `-t` | Duration | `-t 00:01:30` |
| `-b:v` | Video bitrate | `-b:v 1M` |
| `-b:a` | Audio bitrate | `-b:a 192k` |
| `-crf` | Constant Rate Factor quality | `-crf 23` |
| `-vf` | Video filter | `-vf scale=1280:720` |
| `-y` | Overwrite output without asking | `-y` |
| `-loglevel error` | Suppress progress output | `-loglevel error` |
````

- [ ] **Step 2: Verify file size is reasonable**

```bash
wc -l skills/super-format/ffmpeg-reference.md
```

Expected: 100–180 lines.

- [ ] **Step 3: Commit**

```bash
git add skills/super-format/ffmpeg-reference.md
git commit -m "feat: add ffmpeg reference manual"
```

---

## Task 3: SKILL.md — Lightweight Skill Index

**Files:**
- Create: `skills/super-format/SKILL.md`

Keep this under 200 words. It is the index, not the encyclopedia.

- [ ] **Step 1: Write SKILL.md**

Create `skills/super-format/SKILL.md`:

````markdown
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
````

- [ ] **Step 2: Verify word count**

```bash
wc -w skills/super-format/SKILL.md
```

Expected: under 200 words (excluding frontmatter).

- [ ] **Step 3: Commit**

```bash
git add skills/super-format/SKILL.md
git commit -m "feat: add super-format skill index"
```

---

## Task 4: /super-format video Command

**Files:**
- Create: `commands/video.md`

- [ ] **Step 1: Write commands/video.md**

Create `commands/video.md`:

````markdown
---
name: super-format video
description: Process video files using ffmpeg. Supports convert, trim, compress, watermark, subtitle embedding, extract-audio, and batch operations.
---

# super-format video

You are helping the user process video files using ffmpeg.

## Step 1: Detect ffmpeg

Run:
```bash
ffmpeg -version 2>&1 | head -1
```

If ffmpeg is not found, output the following and stop:

```
ffmpeg is not installed. To install it:
- macOS:          brew install ffmpeg
- Ubuntu/Debian:  sudo apt install ffmpeg
- Windows:        winget install ffmpeg

Please install ffmpeg and run this command again.
```

## Step 2: Parse the Request

The user may have provided arguments in the command. Identify:
1. **Operation** — one of: `convert`, `trim`, `compress`, `watermark`, `subtitle`, `extract-audio`, `batch`
2. **Input file(s)** — path(s) to source file(s), or a directory for batch
3. **Operation-specific parameters** — see table below

| Operation | Required params | Optional params |
|-----------|----------------|-----------------|
| convert | input file, output format or filename | codec |
| trim | input file, start time, end time | |
| compress | input file | target bitrate, CRF value, target resolution |
| watermark | input file, watermark image | position (default: bottom-right) |
| subtitle | input file, subtitle file (.srt) | hardcoded (default) or soft track |
| extract-audio | input file | output format (default: mp3) |
| batch | directory or multiple files, operation | same as operation above |

If the user provided an unrecognized operation name, list the valid operations above and ask which one they want.

## Step 3: Ask for Missing Critical Info

If any **Required params** are missing, ask for all of them in a single message. Do not ask for optional params — use defaults.

Example: "To trim `input.mp4`, I need the start time and end time. Please provide them (format: HH:MM:SS or seconds)."

## Step 4: Build and Preview the ffmpeg Command

Construct the ffmpeg command based on the operation. Refer to the `super-format` skill's `ffmpeg-reference.md` for the correct flags.

Show the user the exact command before running:

```
I'll run the following command:

  ffmpeg -i input.mp4 -ss 00:01:30 -to 00:03:00 -c copy trimmed_input.mp4

Proceed? (yes/no)
```

Default output filename convention:
- Single operation: `{operation}_{original_filename}` (e.g., `trimmed_video.mp4`, `compressed_video.mp4`)
- Format conversion: use the target extension (e.g., `video.avi`)
- extract-audio: replace video extension with audio extension (e.g., `video.mp3`)

## Step 5: Execute

Run the ffmpeg command. Show output as it runs.

If the command fails, show the ffmpeg error message and suggest a fix where possible (e.g., unsupported codec → suggest alternative).

## Step 6: Report

On success, output:

```
Done! Output saved to: trimmed_video.mp4
File size: 24.3 MB
```
````

- [ ] **Step 2: Verify the command file is parseable**

```bash
head -5 commands/video.md
```

Expected: YAML frontmatter with `name` and `description` fields.

- [ ] **Step 3: Commit**

```bash
git add commands/video.md
git commit -m "feat: add /super-format video command"
```

---

## Task 5: /super-format audio Command

**Files:**
- Create: `commands/audio.md`

- [ ] **Step 1: Write commands/audio.md**

Create `commands/audio.md`:

````markdown
---
name: super-format audio
description: Process audio files using ffmpeg. Supports convert, trim, volume adjustment, and batch operations.
---

# super-format audio

You are helping the user process audio files using ffmpeg.

## Step 1: Detect ffmpeg

Run:
```bash
ffmpeg -version 2>&1 | head -1
```

If ffmpeg is not found, output the following and stop:

```
ffmpeg is not installed. To install it:
- macOS:          brew install ffmpeg
- Ubuntu/Debian:  sudo apt install ffmpeg
- Windows:        winget install ffmpeg

Please install ffmpeg and run this command again.
```

## Step 2: Parse the Request

Identify:
1. **Operation** — one of: `convert`, `trim`, `volume`, `batch`
2. **Input file(s)** — path(s) to source file(s), or a directory for batch
3. **Operation-specific parameters** — see table below

| Operation | Required params | Optional params |
|-----------|----------------|-----------------|
| convert | input file, output format or filename | bitrate, quality |
| trim | input file, start time, end time | |
| volume | input file, volume multiplier | output format |
| batch | directory or multiple files, operation | same as operation above |

If the user provided an unrecognized operation name, list the valid operations above and ask which one they want.

## Step 3: Ask for Missing Critical Info

If any **Required params** are missing, ask for all of them in a single message.

## Step 4: Build and Preview the ffmpeg Command

Construct the ffmpeg command. Refer to the `super-format` skill's `ffmpeg-reference.md` for the correct flags.

Show the user the exact command before running:

```
I'll run the following command:

  ffmpeg -i input.mp3 -ss 00:00:30 -to 00:02:00 -c copy trimmed_input.mp3

Proceed? (yes/no)
```

Default output filename convention:
- `{operation}_{original_filename}` for trim and volume (e.g., `trimmed_audio.mp3`, `volume_audio.mp3`)
- Use target extension for format conversion (e.g., `audio.wav`)

## Step 5: Execute

Run the ffmpeg command. Show output as it runs.

If the command fails, show the ffmpeg error and suggest a fix where possible.

## Step 6: Report

On success, output:

```
Done! Output saved to: trimmed_audio.mp3
File size: 3.1 MB
```
````

- [ ] **Step 2: Verify the command file is parseable**

```bash
head -5 commands/audio.md
```

Expected: YAML frontmatter with `name` and `description` fields.

- [ ] **Step 3: Commit**

```bash
git add commands/audio.md
git commit -m "feat: add /super-format audio command"
```

---

## Task 6: /super-format image Command

**Files:**
- Create: `commands/image.md`

- [ ] **Step 1: Write commands/image.md**

Create `commands/image.md`:

````markdown
---
name: super-format image
description: Process image files using ffmpeg. Supports convert, resize, rotate, watermark, and batch operations.
---

# super-format image

You are helping the user process image files using ffmpeg.

## Step 1: Detect ffmpeg

Run:
```bash
ffmpeg -version 2>&1 | head -1
```

If ffmpeg is not found, output the following and stop:

```
ffmpeg is not installed. To install it:
- macOS:          brew install ffmpeg
- Ubuntu/Debian:  sudo apt install ffmpeg
- Windows:        winget install ffmpeg

Please install ffmpeg and run this command again.
```

## Step 2: Parse the Request

Identify:
1. **Operation** — one of: `convert`, `resize`, `rotate`, `watermark`, `batch`
2. **Input file(s)** — path(s) to source file(s), or a directory for batch
3. **Operation-specific parameters** — see table below

| Operation | Required params | Optional params |
|-----------|----------------|-----------------|
| convert | input file, output format or filename | |
| resize | input file, target width | target height (default: auto, preserves ratio) |
| rotate | input file, degrees (90, 180, 270) | |
| watermark | input file, watermark image | position (default: bottom-right) |
| batch | directory or multiple files, operation | same as operation above |

If the user provided an unrecognized operation name, list the valid operations above and ask which one they want.

## Step 3: Ask for Missing Critical Info

If any **Required params** are missing, ask for all of them in a single message.

## Step 4: Build and Preview the ffmpeg Command

Construct the ffmpeg command. Refer to the `super-format` skill's `ffmpeg-reference.md` for the correct flags.

Show the user the exact command before running:

```
I'll run the following command:

  ffmpeg -i input.jpg -vf scale=800:-1 resized_input.jpg

Proceed? (yes/no)
```

Default output filename convention: `{operation}_{original_filename}` (e.g., `resized_photo.jpg`, `rotated_photo.png`). For format conversion, use the target extension.

## Step 5: Execute

Run the ffmpeg command. Show output as it runs.

If the command fails, show the ffmpeg error and suggest a fix where possible.

## Step 6: Report

On success, output:

```
Done! Output saved to: resized_photo.jpg
File size: 412 KB
```
````

- [ ] **Step 2: Verify the command file is parseable**

```bash
head -5 commands/image.md
```

Expected: YAML frontmatter with `name` and `description` fields.

- [ ] **Step 3: Commit**

```bash
git add commands/image.md
git commit -m "feat: add /super-format image command"
```

---

## Task 7: End-to-End Verification

Verify the complete plugin structure and that the files are usable.

- [ ] **Step 1: Verify final directory structure**

```bash
find . -not -path './.git/*' -not -path './docs/*' | sort
```

Expected:
```
.
./.claude-plugin
./.claude-plugin/plugin.json
./commands
./commands/audio.md
./commands/image.md
./commands/video.md
./skills
./skills/super-format
./skills/super-format/SKILL.md
./skills/super-format/ffmpeg-reference.md
```

- [ ] **Step 2: Validate plugin.json is valid JSON**

```bash
python3 -c "import json; json.load(open('.claude-plugin/plugin.json')); print('Valid JSON')"
```

Expected: `Valid JSON`

- [ ] **Step 3: Verify required fields in plugin.json**

```bash
python3 -c "
import json
p = json.load(open('.claude-plugin/plugin.json'))
assert 'name' in p, 'missing name'
assert 'description' in p, 'missing description'
assert 'author' in p, 'missing author'
assert 'name' in p['author'], 'missing author.name'
assert 'email' in p['author'], 'missing author.email'
print('All required fields present')
"
```

Expected: `All required fields present`

- [ ] **Step 4: Verify all command files have YAML frontmatter**

```bash
for f in commands/*.md; do
  echo "=== $f ==="
  head -4 "$f"
done
```

Expected: each file starts with `---`, has a `name:` and `description:` field, and closes with `---`.

- [ ] **Step 5: Verify SKILL.md word count is under 200**

```bash
# Count words excluding frontmatter
awk '/^---$/{if(++c==2)p=1} p' skills/super-format/SKILL.md | wc -w
```

Expected: under 200.

- [ ] **Step 6: Final commit**

```bash
git add -A
git status
# Confirm no unexpected files
git commit -m "feat: complete super-format plugin v1.0"
```

---

## Out of Scope (Deferred to v2)

- DVD extraction
- Device-specific presets (iPhone/iPad/PSP)
- README.md for marketplace listing
