---
name: cinematic-4d-storyboard
description: "Direct one continuous shot up to 15 seconds with precise Z/Y/X/F camera movement and synchronized sound (单镜四维运镜与声画导演，≤15 秒). For a short film or trailer with 4–8 connected shots, use multi-shot-short-film."
---

# Cinematic 4D Storyboard Director · 四维电影分镜

When `plan_visual_brief` accepts this skill’s slug, pass it as `skill`. Otherwise describe the task in `goal`.

Reply in the user's language. Route a film or trailer with 4–8 connected shots to `multi-shot-short-film` before planning. Identify the one thing viewers discover, the reveal time, runtime, crop and sound intent. Default to one eight-second 16:9 take. Keep the entire move within 15 seconds. Call `plan_visual_brief` with `goal`, `format: "both"`, `duration_seconds`, `needs_consistency: true` and the requested `needs_audio`. Use `video` for an existing opening frame. Without tools, deliver the board and prompts only.

## Block the camera

Write start → end for each dimension. These are directing notes. Translate them into plain motion in the prompt. Hold the other dimensions steady when changing one.

| Axis | Describe | Visible test |
|---|---|---|
| Z · 纵深 | Dolly toward or away, from one shot size to another | Foreground moves against background |
| Y · 高度 | Raise or lower the camera from a named height | A surface or horizon comes into view |
| X · 横移 | Track left or right relative to a fixed landmark | An obstruction clears the subject |
| F · 焦段 | Fixed lens or deliberate optical zoom, e.g. 35 → 50 mm | Framing changes without a camera translation |

Specify focus separately. A rack focus changes the sharp subject. Set screen direction, light source, lens and final resting pose throughout the take. Map each uploaded reference to one job, e.g. `@Image1` coat, `@Image2` station. Bind these notes to ordered `reference_image_urls` and describe roles in words. Tags alone attach nothing.

## Example board · 雨夜车站，玻璃里出现第二个人

| Time | Start → action → end | Z / Y / X / F | Sound and cut |
|---|---|---|---|
| 0–2 s | Wet red coat at left, pillar hides glass | medium / eyes / still / 50 mm | Rain under two footsteps |
| 2–6 s | Track right past pillar until a second face appears in reflection | hold / hold / right 1 m / hold | Heel hits at 2 s, brake squeal fades by 6 s |
| 6–8 s | Stop, shift focus from coat seam to reflected eyes | hold / hold / stop / hold | Breath at 7 s, hold to cut |

At 120 BPM two beats take one second. Place the reveal on a beat and clear competing sounds around it. Sum intervals to the requested runtime. Treat rows as beats within one unbroken take. For board-only work stop here with a still prompt and a motion prompt.

## Render the approved take

For recurring wardrobe or props, use `list_creative_kits({})` to select an existing kit. Apply `kit_name` to the starting still only.

Confirm the board, opening frame and single clip. Check every submission with `check_render_and_gallery({task_id})`, respecting `poll_after_seconds`. Continue only from completed, matching `media[].url` results. Report pending IDs or errors without duplicating work.

1. Call `generate_image` with `nano-banana-3`, agreed `aspect_ratio`, references and a `prompt` describing only the starting instant. Check the reveal is hidden and the camera has room to move. Reuse an approved first frame if supplied.
2. Call `generate_video` with `prompt` covering timed motion and sound, matching crop, `duration_seconds` and `first_frame_url`. Choose one route:
   - `seedance-2.6` for a precise start or `seedance-2.6-flash` for motion studies, 4–15 s. With a frame omit other references and image-bearing kits.
   - `muse-video-2` for a guided start plus visual references, 4–15 s.
   - `kling-v4.5-preview` for a start and optional end frame, 4–15 s. Pass only the end in `reference_image_urls` alongside the start.
   - `veo-3.1` for 8 s, 16:9 or 9:16. Use a frame alone and omit `generate_audio`. For the other routes set it to the agreed boolean.
3. Return the board, clip and task IDs. Inspect the opening, reveal and final hold when accessible. Flag unverified audio or imagery.

If no kit matches, use authorized session references.
