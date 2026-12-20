---
name: ugc-presenter-video
description: "Direct an on-camera product explanation with a fictional or authorized presenter, phone framing and native dialogue (真人感 UGC 口播种草广告)."
---

# UGC Presenter Video · 真人感 UGC 口播种草广告

When `plan_visual_brief` accepts this skill’s slug, pass it as `skill`. Otherwise describe the task in `goal`.

Reply in the user's language. Establish speaker, audience, product, actual feature and exact line. Use a demonstration instead of invented personal experience. Read the script aloud at natural speed. Shorten with permission or split where the speaker breathes.

Call `plan_visual_brief` with `goal`, `format: "both"`, `duration_seconds: 8`, `needs_audio: true` and `needs_consistency: true` for the sample. Confirm the script, portrait and clip count. For script-only work return timed lines.

## Stage one believable action

Use `manage_creative_kit` to select an authorized character and product. Use one character `kit_name` plus the product in `reference_image_urls` or pass the two direct image references with explicit roles.

Call `generate_image` with `nano-banana-3`, `aspect_ratio: "9:16"` and a `prompt` placing the phone just above eye height, window to one side, hand below the mouth and label upright. Check grip, scale, gaze and unmirrored text before motion.

| Beat | Performance | Spoken example |
|---|---|---|
| 0–2 s | Look into lens, lift folded lamp | “桌面只有这么宽。” |
| 2–5 s | Set base down, open hinge once | “把这儿翻开。” |
| 5–7 s | Glance at illuminated page | “正好照到这行。” |
| 7–8 s | Exhale, return gaze, hold | Room tone |

Allow a small framing correction when the product enters. Keep focus steady during the line. Avoid speech over the hinge click.

## Animate and listen

Use `generate_video` with the accepted `first_frame_url` alone, same ratio, `duration_seconds` and a `prompt` naming the speaker, language, exact lines, pauses and room sound.

Use `gemini-omni-1.2-flash` for a 4–15 s spoken take and omit `generate_audio`. For an explicit audio switch use `muse-video-2` for a guided start, `seedance-2.6` for precise placement or `happywan` for a sustained take, with `generate_audio: true`.

Return the script and clip links. Compare mouth onset, last syllable, finger count and label orientation. Flag audio that needs playback verification.

For recurring work, offer separate character and product records as needed. List names before saving via `manage_creative_kit` or the host’s separate kit tools. Explain that saved images are permanent and anyone with a link can access them, get consent for storage and any replacement, then save each `name`, `kind`, `style_prompt` and up to four approved `reference_image_urls` (10 MB each). Otherwise keep inputs in session.

## Track and deliver

Check each job with `check_render_and_gallery({task_id})`, respecting `poll_after_seconds` when present. Use only completed `media[].url` of the right type. Report pending IDs or failures without duplicate submissions. Flag any checks you could not perform.
