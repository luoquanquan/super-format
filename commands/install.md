---
name: super-format install
description: Install super-format skill and commands to ~/.claude for local use. Copies skill files and slash commands so they are available in all projects.
---

# super-format install

You are installing the super-format plugin to the user's local Claude directory.

## Step 1: Locate the plugin source

The plugin source directory is the directory containing this command file. Find it:

```bash
# This command file lives at: <plugin-root>/commands/install.md
# Determine the plugin root by finding where this repo is checked out
dirname "$(dirname "$(realpath "$0" 2>/dev/null || echo "$BASH_SOURCE")")" 2>/dev/null
```

If that doesn't work, ask the user: "What is the full path to the super-format plugin directory?"

Alternatively, use the current working directory if the user ran this command from inside the plugin directory.

The plugin root should contain: `.claude-plugin/`, `skills/`, `commands/`.

## Step 2: Check destinations exist

```bash
ls ~/.claude/skills/
ls ~/.claude/commands/
```

If either directory doesn't exist, create it:

```bash
mkdir -p ~/.claude/skills
mkdir -p ~/.claude/commands
```

## Step 3: Copy the skill

```bash
cp -r <plugin-root>/skills/super-format ~/.claude/skills/super-format
```

If `~/.claude/skills/super-format` already exists, ask the user: "super-format skill already installed. Overwrite? (yes/no)"

If yes: `rm -rf ~/.claude/skills/super-format && cp -r <plugin-root>/skills/super-format ~/.claude/skills/super-format`

## Step 4: Copy the commands

Copy each command file (skip install.md itself):

```bash
cp <plugin-root>/commands/video.md ~/.claude/commands/video.md
cp <plugin-root>/commands/audio.md ~/.claude/commands/audio.md
cp <plugin-root>/commands/image.md ~/.claude/commands/image.md
```

If any target file already exists, overwrite it without asking (commands are idempotent to reinstall).

## Step 5: Verify

```bash
ls ~/.claude/skills/super-format/
ls ~/.claude/commands/ | grep -E 'video|audio|image'
```

Expected:
- `~/.claude/skills/super-format/` contains `SKILL.md` and `ffmpeg-reference.md`
- `~/.claude/commands/` contains `video.md`, `audio.md`, `image.md`

## Step 6: Report

On success, output:

```
super-format installed successfully!

Skill:    ~/.claude/skills/super-format/
Commands: ~/.claude/commands/video.md
          ~/.claude/commands/audio.md
          ~/.claude/commands/image.md

Restart Claude Code (or start a new session) for the changes to take effect.
Then use:
  /super-format video   — process video files
  /super-format audio   — process audio files
  /super-format image   — process image files
```
