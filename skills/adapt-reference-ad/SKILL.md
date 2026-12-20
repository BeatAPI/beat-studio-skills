---
name: adapt-reference-ad
description: "Turn supplied ad key frames or a shot description into an original campaign using the user's own product (参考广告拆解与品牌复刻)."
---

# Adapt a Reference Ad · 参考广告拆解与品牌复刻

When `plan_visual_brief` accepts this skill’s slug, pass it as `skill`. Otherwise describe the task in `goal`.

Work in the user's language. Obtain timecoded stills, visible footage or a beat description plus the replacement product and verified benefit. If the link cannot be viewed, request frames. Mark estimated timings. Never pass a video URL as an image.

Call `plan_visual_brief` with `goal`, `format: "both"`, `needs_consistency: true`, sound intent and per-take `duration_seconds`. Confirm the new board and render count. For analysis only deliver the breakdown.

## Map each cut to a new action

Log each second of the first three seconds, then mark the remaining cuts. Distinguish what is visible from why it might work. Example for an eight-second lamp demo:

| Time | Function | New action |
|---|---|---|
| 0–1 | Interrupt | A page falls into shadow |
| 1–2 | Make the problem legible | Pencil stops at a line |
| 2–3 | Reveal | A folded lamp slides into view |
| 3–6 | Show evidence | Hinge opens and light reaches the line |
| 6–8 | Close | Hold the actual silhouette beside the lit page |

Replace source faces, wording, graphics and music with original material. Preserve only the intended contrast and rhythm. Reject unsupported comparisons.

## Produce the new take

Use `manage_creative_kit` to select product and brand records. Use one product `kit_name` and translate brand colors and type rules into the `prompt`. With no kit, use authorized product `reference_image_urls`.

Call `generate_image` with `nano-banana-3` for each new opening or `gpt-image-2.6-flare` for a graphic end card. Keep a later reveal out of the first frame.

Call `generate_video` per approved take with the opening `first_frame_url` alone, `aspect_ratio`, duration and timed `prompt`. Use `seedance-2.6` for a precise start or `muse-video-2` for guidance (4–30 s). Set `generate_audio` as agreed for these. For `veo-3.1` use 8 s, 9:16 or 16:9 and omit that flag.

Return a source-to-new beat table, clip links and cut notes. Check the first three seconds muted, then confirm product identity, factual support and ending legibility.

For recurring work, offer separate product and brand records as needed. List names before saving via `manage_creative_kit` or the host’s separate kit tools. Explain that saved images are permanent and anyone with a link can access them, get consent for storage and any replacement, then save each `name`, `kind`, `style_prompt` and up to four approved `reference_image_urls` (10 MB each). Otherwise keep inputs in session.

## Track and deliver

Check each job with `check_render_and_gallery({task_id})`, respecting `poll_after_seconds` when present. Use only completed `media[].url` of the right type. Report pending IDs or failures without duplicate submissions. Flag any checks you could not perform.
