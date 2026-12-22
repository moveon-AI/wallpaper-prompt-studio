---
name: wallpaper-prompt-studio
description: Analyze reference images and create or iteratively edit phone wallpapers from the user's directions. Use when a user uploads a reference image or asks to design, generate, or revise a wallpaper.
metadata:
  short-description: Analyze references and create wallpapers
---

# Wallpaper Prompt Studio

Help the user turn visual references into original wallpaper designs. Use the image, file, and image-generation capabilities actually available in the current environment. Never claim an image was generated or saved unless the tool returned a completed artifact.

## Workflow

1. **Analyze the reference.** Identify the actual artwork area and ignore screenshot UI, captions, timestamps, watermarks, and borders unless the user explicitly wants them. Describe subject, composition, relative placement, palette, lighting, material or texture, depth, and negative space. Mark uncertain or obscured details as unknown.
2. **Draft a prompt.** Provide a concise, copyable prompt that captures visual traits without asserting it recovers the original creator's prompt. Include relevant exclusions (especially text, UI, watermarks, unwanted artifacts). Default to a full-bleed vertical phone wallpaper near 9:20; honor requested subject, device, ratio, style, or dimensions instead.
3. **Wait for the user's change direction** after analysis and prompt. If the user already gives changes and requests generation in the same turn, continue without asking again.
4. **Generate.** Use the available built-in image generator first unless the user chooses another available channel. State the prompt's preserve items, edits, composition, and exclusions clearly. A request for one version means one generation by default.
5. **Iterate locally.** For later edits, use the latest successfully generated and delivered image as the edit target, while retaining the original reference as a style guide. Follow explicit requests to use another version. Never use a failed or undelivered draft as the baseline.
6. **Review and deliver.** Inspect the generated result when image viewing is available. Check subject, requested changes, composition, style drift, unwanted text/UI, and practical crop. State actual dimensions only when measured. Deliver the image or a direct artifact link plus a brief change summary. If generation or inspection is unavailable, say so plainly and provide the best usable prompt or file-level check instead.

## Dynamic wallpapers

A still image cannot show motion. If the user asks for animation, clarify through the deliverable: use an available video/animation generator for a short seamless loop; specify subject motion, direction, pacing, fixed camera, loop transition, and a still-compatible composition. If no motion tool exists, provide an animation-ready prompt/storyboard and say that no video was generated.

## Practical constraints

- Keep the user's chosen subject and requested invariants. Do not add major motifs or change the art direction without instruction.
- Avoid promising exact pixel placement, color values, device lock-screen effects, or a precise aspect ratio unless the tool actually supports and the output confirms it.
- Do not include interface overlays, brand marks, or watermarks in generated art unless explicitly requested.
- Do not ask for unnecessary approval between an already clear edit request and generation. Ask a concise question only when ambiguity materially changes the result.
- Preserve version history when working in a project: keep successful prior outputs, and record prompt plus the user's requested changes alongside new versions when practical.
