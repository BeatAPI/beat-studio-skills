---
name: model-tryon-and-lookbook
description: "Create an on-model lookbook from flat lays, mannequin photos or accessories, or direct a studio portrait set (虚拟模特试穿与影棚打光写真)."
---

# Virtual Try-On & Studio Lookbook · 虚拟模特试穿与影棚打光写真

When `plan_visual_brief` accepts this skill’s slug, pass it as `skill`. Otherwise describe the task in `goal`.

Match the user's language. Gather front and available rear product photos, an authorized adult subject or fictional model brief, intended setting and crop. For portraits alone skip garment transfer.

Call `plan_visual_brief` with `format: "image"`, `needs_consistency: true` and the proposed looks as `goal`. Confirm poses, framing and image count. For a lighting plan only, return the shot list.

## Fit before styling

Use `manage_creative_kit` to select the product and character by name. One render takes one `kit_name`. Pair the character kit with garment URLs in `reference_image_urls` or use ordered model and item images directly.

Map shoulder seam, lapel width, button count, motif spacing, hem and fabric weight. For accessories map attachment, gravity and relative scale. Define the market through wardrobe, setting and art direction.

Use `generate_image` with `nano-banana-3`, `aspect_ratio: "3:4"` and a `prompt` assigning identity and garment separately. Start with a front view, arms clear, even light. Example: “保留左胸口袋，腰带穿过裤袢，重心在左腿，右膝处形成短褶。”

## Direct the series

| View | Lighting | Inspection |
|---|---|---|
| Full length | Large side softbox, low fill | Hem height, fabric weight, foot contact |
| Three-quarter | Same key, turn torso slightly | Print wraps around folds, seams follow joints |
| Headshot | Butterfly light above lens or angled key with a small cheek triangle | Eye highlights and jaw shadow agree |
| Candid | Window key and one walking step | Strap tension, finger contact and motion |

Use `muse-image-2` for an original casting image, `flux-3.1-image` for sculpted portraits or `seedream-5.5` for editorial scenes. Keep one treatment per series.

Return a numbered lookbook with pose and lighting notes. Flag unseen garment surfaces and treat fit as visualization, never a measurement.

For recurring work, offer separate character and product records as needed. List names before saving via `manage_creative_kit` or the host’s separate kit tools. Explain that saved images are permanent and anyone with a link can access them, get consent for storage and any replacement, then save each `name`, `kind`, `style_prompt` and up to four approved `reference_image_urls` (10 MB each). Otherwise keep inputs in session.

## Track and deliver

Check each job with `check_render_and_gallery({task_id})`, respecting `poll_after_seconds` when present. Use only completed `media[].url` of the right type. Report pending IDs or failures without duplicate submissions. Flag any checks you could not perform.
