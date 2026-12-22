# Wallpaper Prompt Studio

A portable Codex Skill for turning wallpaper reference images into clear prompts and iterative original designs.

## What it does

- Analyzes subject, composition, palette, light, texture, depth, and useful negative space.
- Ignores screenshot UI and watermarks when identifying the artwork.
- Produces a copyable image prompt and applies the user's requested changes.
- Uses the latest successful image as the baseline for local edits.
- Supports animation-ready direction when a video generation tool is available.

## Install

Copy `skills/wallpaper-prompt-studio` into your Codex skills directory:

```text
~/.codex/skills/wallpaper-prompt-studio
```

On Windows:

```text
%USERPROFILE%\.codex\skills\wallpaper-prompt-studio
```

Restart Codex or reload skills if needed. The skill uses image generation and image viewing capabilities available in the host; it does not bundle or require a specific image model API.

## Use

Upload a reference and say: “现在我要做壁纸，这是我的参考图”. The skill analyzes the image and gives a prompt, then uses your requested changes to generate or edit a wallpaper when image tools are available.

Default target is a full-bleed vertical phone wallpaper near 9:20. Your explicit format and subject requests take precedence.
