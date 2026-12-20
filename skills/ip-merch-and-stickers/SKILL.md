---
name: ip-merch-and-stickers
description: "Extend an existing mascot into blind-box figures, merchandise or a family of animated reactions (IP 潮玩盲盒与动态表情包)."
---

# IP Merch & Animated Stickers · IP 潮玩盲盒与动态表情包

When `plan_visual_brief` accepts this skill’s slug, pass it as `skill`. Otherwise describe the task in `goal`.

Respond in the user's language. Start with an authorized mascot image or use `manage_creative_kit` to list and select its character or brand kit. Keep three unmistakable features, e.g. one bent ear, a crescent tail and a navy scarf.

Call `plan_visual_brief` with `goal`, `needs_consistency: true` and `format` set to `image` for stills or `both` for stills and loops. Confirm the product types, expressions and render count. For concepts only, deliver the matrix.

## Design for the surface

| Output | Preserve | Change |
|---|---|---|
| Blind box · 盲盒 | Head ratio and ear bend | Replace floating parts with supported forms, show front, side and box silhouette |
| Pin or tote · 周边 | Large color blocks and scarf knot | Thicken tiny gaps for enamel or simplify to two inks for fabric |
| Sticker · 表情包 | Outline, eye spacing and padding | Change eyebrows, hands and one motion accent per reaction |

Use `generate_image` with `kit_name` or ordered `reference_image_urls`, a material-specific `prompt` and `aspect_ratio`. Use `nano-banana-3` for likeness, `muse-image-2` for illustrated poses, `seedream-5.5` for vinyl lighting or `gpt-image-2.6-flare` for packaging type.

Test one item first. Compare the silhouette at icon size. For a sticker set render each pose separately at 1:1 with an even contrasting background and room around extremities.

## Animate one readable gesture

Example: “收到！耳朵先动，点头一次，围巾慢半拍落稳。” Keep camera and feet fixed.

Call `generate_video` with `seedance-2.6-flash`, the accepted sticker as `first_frame_url` alone, `duration_seconds: 4`, `aspect_ratio: "1:1"`, `generate_audio: false` and a `prompt` timing anticipation, gesture and return.

Compare first and last poses, edge clearance and tail motion. Deliver labeled stills or clips. Identify any trimming, transparency or sticker-format conversion still needed.

For recurring work, offer a character or brand record as needed. List names before saving via `manage_creative_kit` or the host’s separate kit tools. Explain that saved images are permanent and anyone with a link can access them, get consent for storage and any replacement, then save each `name`, `kind`, `style_prompt` and up to four approved `reference_image_urls` (10 MB each). Otherwise keep inputs in session.

## Track and deliver

Check each job with `check_render_and_gallery({task_id})`, respecting `poll_after_seconds` when present. Use only completed `media[].url` of the right type. Report pending IDs or failures without duplicate submissions. Flag any checks you could not perform.
