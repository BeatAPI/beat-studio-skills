---
name: photo-style-restyler
description: "Restyle supplied portraits, pets or photographs, or repair plastic skin, anatomy and inconsistent lighting (照片跨画风转绘与去 AI 味精修)."
---

# Photo Restyler & Realism Finisher · 照片跨画风转绘与去 AI 味精修

When `plan_visual_brief` accepts this skill’s slug, pass it as `skill`. Otherwise describe the task in `goal`.

Match the user's language. Obtain the source photograph and the desired finish. Preserve camera angle, age cues, expression, gaze, fur pattern and distinctive asymmetry. For a product-only cleanup use the product retouch workflow.

Call `plan_visual_brief` with `goal`, `format: "image"` and `needs_consistency: true` for a series. Agree on a pilot, crop and total count. For a recipe request stop at the edit specification.

## Choose one direction per pass

| Finish | Translate | Protect |
|---|---|---|
| Watercolor · 水彩 | Merge distant edges into paper washes, reserve dry strokes for eyes | Profile and white markings |
| Ink or cel · 线稿 | Vary contour weight, group shadows into two shapes | Eyelid angle and jaw |
| Clay · 黏土 | Rounded forms, faint tool marks, soft contact shadows | Ear length, posture and scale |
| Realism · 自然精修 | Restore local texture, joint bends, plausible reflections and shadow direction | Existing pores, scars, natural folds and actual light source |

For realism name the defect first. Example: “只改握杯的手，拇指压在杯柄外侧，指节弯曲与接触阴影对应，脸和背景不动。” Avoid uniform grain as a substitute for skin texture.

## Render the pilot

Use `generate_image` with the original first in `reference_image_urls`, a compatible `aspect_ratio` and a `prompt` separating fixed traits from the edit. Start with `nano-banana-3` for close likeness, `flux-3.1-image` for light repair, `seedream-5.5` for washes or `mj-v9` for loose interpretations.

Compare landmarks at full size and the silhouette at a glance. If the face drifts, reduce the style change and restart from the source after approval.

For a series use `manage_creative_kit` to select an existing brand look by name or repeat the approved material description. Keep each person's original as their own identity reference.

Return source-to-result pairs and note which defects remain visible.

On hosts with separate kit tools, use the list tool for lookup. If no kit matches, use authorized session references.

## Track and deliver

Check each job with `check_render_and_gallery({task_id})`, respecting `poll_after_seconds` when present. Use only completed `media[].url` of the right type. Report pending IDs or failures without duplicate submissions. Flag any checks you could not perform.
