# Wallpaper workflow

## Reference analysis

Describe only visible evidence. First identify whether the upload is a clean artwork, a screenshot, a collage, or a device mockup. Separate the wallpaper area from interface overlays. Do not infer hidden details behind overlays.

Use a compact analysis with:

- **Subject and hierarchy:** main subject, secondary elements, scale and focal point.
- **Composition:** approximate positions, direction of movement, density, framing, and negative space. Give percentages only as visual estimates.
- **Palette and light:** dominant colors, accent colors, contrast, light direction, softness, and mood.
- **Material and style:** visible surface qualities and rendering style, without piling on generic style labels.
- **Depth and focus:** foreground, middle ground, background, occlusion, perspective, and lens blur separately.
- **Phone fit:** likely crop risks and whether the lock-screen clock needs open space.

Say when a detail is uncertain. A reverse prompt is a new, useful description based on appearance; it is not the original creator's prompt.

## Prompt structure

Use the user's language and write one copyable prompt. Include:

1. Subject and setting.
2. Composition and placement.
3. Palette, lighting, materials, and depth.
4. Mood and level of detail.
5. Wallpaper ratio/orientation, with the default near 9:20 portrait.
6. Explicit exclusions only where useful, such as text, logos, watermarks, interface elements, or unwanted motifs.

Keep prompt priorities aligned with the reference. Avoid contradictory instructions (for example, “minimal” plus “dense all-over detail”). Do not claim a model will reproduce exact pixels, color values, depth effects, or screen fit.

## Translating edits

Before generation, internally or briefly identify:

- **Keep:** elements the user wants preserved or did not ask to change.
- **Change:** explicit edits and their intended visual impact.
- **Composition:** what needs to move, grow, shrink, or leave open space.
- **Avoid:** failure modes relevant to this request.

Interpret relative edits in context. If a user says “more top space,” reduce content density in the top region; do not add arbitrary percentages unless they specify a measurable target. Resolve incompatible constraints with one short question.

## Iteration

Use the most recent successfully generated and delivered output as the image edit target. Keep the original reference as the style guide. Tell the image tool which image is the target and which is the style reference when multiple inputs are supported. Preserve everything outside the requested edit. If an edit call fails, retain the last good version and do not claim the failed output is a new baseline.

If no image edit capability exists, supply an edit prompt that names the target version and requested local changes. Do not imply that the edit happened.

## Dynamic output

For motion, define a short loop with a fixed camera by default. Specify start state, direction/order of reveal, pace, secondary motion, end state, and how the end returns to the start. Keep lock-screen area legible. A prompt for motion is not a rendered video; only report a video after an actual tool returns it.

## Final review

When image viewing exists, compare output to the user's keep/change list and check composition, unwanted text, artifacts, style drift, and crop. Check actual dimensions from the file when possible. Deliver the image directly and summarize meaningful changes or residual deviations. If inspection is unavailable, distinguish file checks from visual review.
