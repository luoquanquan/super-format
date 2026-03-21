# super-format Plugin Design

**Date:** 2026-03-22
**Status:** Approved

## Overview

`super-format` is a Claude Code plugin that brings Format Factory-style media processing capabilities to the terminal. Built on ffmpeg, it provides both an interactive slash command interface and a reference skill that Claude can consult when helping with media processing tasks.

## Goals

- Cover the full spectrum of media operations: video, audio, and image processing
- Work as both a Claude skill (reference manual) and interactive slash commands
- Auto-detect ffmpeg and guide users through installation when missing
- Smart parameter handling: execute directly when enough info is provided, ask only when critical info is missing
- Publishable to the claude-plugins-official marketplace

## Plugin Structure

```
super-format/
├── .claude-plugin/
│   └── plugin.json              # Plugin metadata (name, description, version)
├── skills/
│   └── super-format/
│       ├── SKILL.md             # Lightweight skill index and quick reference
│       └── ffmpeg-reference.md  # Full ffmpeg command reference (100+ lines)
└── commands/
    ├── video.md                 # /super-format video command
    ├── audio.md                 # /super-format audio command
    └── image.md                 # /super-format image command
```

**Key decisions:**
- `SKILL.md` stays under 200 words to avoid context bloat — it's the index, not the encyclopedia
- `ffmpeg-reference.md` is loaded on demand, keeping everyday usage lightweight
- Three separate command files keep concerns isolated and make individual operations easy to extend

## Skill Design (SKILL.md)

**Trigger description:**
> Use when user asks to convert, trim, compress, extract audio from video/audio/image files, or when ffmpeg operations are needed for media processing

**Sections:**

| Section | Content |
|---------|---------|
| Overview | What super-format is; ffmpeg as the engine |
| ffmpeg Detection | Detection command + install guides for macOS (brew), Linux (apt), Windows (winget) |
| Quick Reference | One-line example per operation category |
| Supported Operations | Bulleted list of video/audio/image operations |
| Full Reference | Link to `ffmpeg-reference.md` |

**ffmpeg-reference.md chapters:**
- **Video:** format conversion, trim (time range), compress (bitrate/resolution), watermark overlay, subtitle embedding, batch processing
- **Audio:** format conversion, trim, extract from video, volume adjustment, batch processing
- **Image:** format conversion, resize, rotate, watermark, batch processing
- **Common flags:** codec shortcuts, quality presets, output naming conventions

## Command Design

### Shared Execution Flow

All three commands follow the same pipeline:

1. **Detect ffmpeg** — if missing, print platform-specific install instructions and stop
2. **Parse arguments** — identify operation type, input file(s), and target parameters
3. **Ask for missing critical info** — batch all missing questions into one message (ask at most once)
4. **Preview command** — show the exact ffmpeg command before running; ask for confirmation
5. **Execute** — run ffmpeg with progress output
6. **Report** — show output file path and file size on completion

### Supported Sub-operations

| Command | Sub-operations |
|---------|---------------|
| `/super-format video` | convert, trim, compress, watermark, subtitle, extract-audio, batch |
| `/super-format audio` | convert, trim, volume, batch |
| `/super-format image` | convert, resize, rotate, watermark, batch |

### Smart Parameter Handling

| Input | Behavior |
|-------|----------|
| `/super-format video input.mp4 output.avi` | Infer format conversion, show preview + confirm, then execute |
| `/super-format video trim input.mp4` | Recognize trim intent, ask for start/end time, then show preview + confirm |
| `/super-format video input.mp4` | Ask what operation the user wants |
| Directory path or multiple files | Automatically switch to batch mode |
| Unrecognized sub-operation (e.g., `foobar`) | List valid operations and ask the user to choose |

**Note:** "Execute directly" always means skipping the clarifying-questions step, never skipping the preview/confirmation step. Every execution path shows the ffmpeg command and waits for user confirmation before running.

### Batch Processing

When a directory or multiple files are provided, Claude loops over each file, applies the same operation, and reports a summary (files processed, total size saved, any errors).

## plugin.json Metadata

Required fields based on marketplace schema:

```json
{
  "name": "super-format",
  "description": "ffmpeg-powered media processing: convert, trim, compress, extract audio, add watermarks, and more for video, audio, and image files",
  "author": {
    "name": "<author name>",
    "email": "<author email>"
  }
}
```

Note: `version` is not part of the marketplace schema. The required fields are `name`, `description`, and `author` (with `name` and `email` subfields).

## Out of Scope

- GUI or web interface
- Cloud-based processing (all operations run locally via ffmpeg)
- DVD extraction (deferred to v2)
- Device-specific presets (iPhone/iPad/PSP — deferred to v2)

## Success Criteria

- All three commands handle their respective media types end-to-end
- ffmpeg detection works on macOS, Linux, and Windows with correct install guidance
- Smart parameter handling reduces back-and-forth for common operations
- SKILL.md enables Claude to answer ffmpeg questions without invoking a command
- Plugin passes marketplace validation (valid plugin.json, correct directory structure)
