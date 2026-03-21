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
