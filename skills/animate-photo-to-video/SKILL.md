---
name: animate-photo-to-video
description: "Animate a photo, product still or poster into a short motion study, two-frame transition or crop variation (静图活化、首尾帧运镜与广告变体)."
---

# Animate a Photo & Match Endpoints · 静图活化、首尾帧运镜与广告变体

When `plan_visual_brief` accepts this skill’s slug, pass it as `skill`. Otherwise describe the task in `goal`.

Match the user's language. Obtain an authorized direct HTTPS start image or use `manage_creative_kit` to select a product or brand image. For a transition obtain the end image too. Check aspect ratio, object scale, horizon and direction before interpolation.

Call `plan_visual_brief` with `format: "video"`, `goal`, `duration_seconds` (default 8) and `needs_audio`. Confirm motion, versions and crop. For direction only, return the timed motion specification.

## Protect the still

Mark stationary elements such as a logo, packaging seam or face. Choose one moving layer. Example: “瓶身与文字固定，柔光从左向右扫过，瓶底接触阴影不漂移。”

| Time | Action |
|---|---|
| 0–1 s | Establish the original framing |
| 1–6 s | Move one light, fabric edge or camera path with eased acceleration |
| 6–8 s | Settle on the target and hold for comparison |

For a loop, return to the starting pose and match velocity at the seam. For A/B versions vary one of direction, amplitude or crop. Reframe a still before motion if the target would clip protected content.

## Select the input mode

Use `generate_video` with `model`, `prompt`, `duration_seconds` and `first_frame_url`. Omit image kits after extracting the actual frame.

- Two endpoints: `kling-v4.5-preview` with only the end in `reference_image_urls`. Match crops. Avoid forcing a large viewpoint change through unseen geometry.
- Precise opening: `seedance-2.6-flash` with no extra references.
- Guided opening: `muse-video-2` or `pixverse-v7`. Both treat the supplied still as direction.
- Frame-led motion: `minimax-h3` with the start alone, omit `aspect_ratio` and `generate_audio`. For `veo-3.1` use a single start, exactly 8 s, 16:9 or 9:16 and omit `generate_audio`.

For the first three routes set `generate_audio` as agreed. Return labeled links, check start, midpoint and finish against fixed landmarks and flag any loop seam or text distortion.

On hosts with separate kit tools, use the list tool for lookup. If no kit matches, use authorized session references.

## Track and deliver

Check each job with `check_render_and_gallery({task_id})`, respecting `poll_after_seconds` when present. Use only completed `media[].url` of the right type. Report pending IDs or failures without duplicate submissions. Flag any checks you could not perform.
