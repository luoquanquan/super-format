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

The user may have provided arguments in the command. Identify:
1. **Operation** — one of: `convert`, `trim`, `volume`, `batch`
2. **Input file(s)** — path(s) to source file(s), or a directory for batch
3. **Operation-specific parameters** — see table below

| Operation | Required params | Optional params |
|-----------|----------------|-----------------|
| convert | input file, output format or filename | bitrate, quality |
| trim | input file, start time, end time | |
| volume | input file, volume multiplier | output format (default: same as input) (state default and confirm before proceeding) |
| batch | directory or multiple files, operation | same as operation above |

If the user provided an unrecognized operation name, list the valid operations above and ask which one they want.

## Step 3: Ask for Missing Critical Info

If any **Required params** are missing, ask for all of them in a single message. Do not ask for optional params — use defaults.

Example: "To trim `input.mp3`, I need the start time and end time. Please provide them (format: HH:MM:SS or seconds)."

## Step 4: Build and Preview the ffmpeg Command

Construct the ffmpeg command. Refer to the `super-format` skill's `ffmpeg-reference.md` for the correct flags.

Show the user the exact command before running:

```
I'll run the following command:

  ffmpeg -i input.mp3 -ss 00:00:30 -to 00:02:00 -c copy trimmed_input.mp3

Proceed? (yes/no)
```

For `batch`, show the shell loop that will be executed (e.g., `for f in *.wav; do ffmpeg ...; done`) rather than a single-file command.

If the user replies "no", ask what they'd like to change (different output filename, different parameters, etc.) and rebuild the command.

Default output filename convention:
- `{operation}_{original_filename}` for trim and volume (e.g., `trimmed_audio.mp3`, `volume_audio.mp3`)
- Use target extension for format conversion (e.g., `audio.wav`)

## Step 5: Execute

Run the ffmpeg command. Show the output when the command completes.

If the command fails, show the ffmpeg error and suggest a fix where possible (e.g., unsupported codec → suggest alternative).

## Step 6: Report

On success, run `ls -lh <output_file>` to get the real file size, then output:

```
Done! Output saved to: trimmed_audio.mp3
File size: 3.1 MB
```
