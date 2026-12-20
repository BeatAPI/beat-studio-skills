---
name: product-video-ads
description: "Turn one product photo into three product-led video variants (产品短视频广告、前三秒钩子、产品演示) with distinct openings and a shared demonstration."
---

# Three-Hook Product Video Ads · 产品短视频广告

When `plan_visual_brief` accepts this skill’s slug, pass it as `skill`. Otherwise describe the task in `goal`.

Use the user's language. Get one authorized, reachable HTTPS product image, the audience's problem and a verifiable action the item performs. Preserve label, scale, part count and finish. With only a photo, stay with visible features. Do not invent test results or customer testimony.

## One experiment, three openings

Default to 9:16 and eight seconds per variant. Call `plan_visual_brief` with `format: "both"`, `goal` naming the product, audience and demonstration, `duration_seconds: 8`, `needs_consistency: true` and the audio intent. For concepts only or absent tools, deliver the table and prompts.

Example for a folding lamp with a verified hinge. Each opening lands on the **same** pose at 3 s: folded lamp centered, right hand resting on hinge.

| Hook | 0–1 s | 1–3 s | Sound |
|---|---|---|---|
| A · Problem / 痛点 | Notebook bumps a crowded desk edge | Hand clears one narrow space and sets the lamp down | Paper scrape |
| B · Detail / 细节 | Macro of a thumb finding the hinge | Pull back to show the full folded shape | Fingertip taps metal |
| C · POV / 第一视角 | Hand pulls folded lamp from a bag | Phone-height view follows it onto the desk | Zipper, quiet “看这里。” |

**Shared 3–8 s:** At 3–6 s open the hinge once, base planted. At 6–8 s hold the lamp above the notebook, room tone underneath. Keep the same model, hand, light direction, crop and closing line. For a handheld shot allow small settling motion while keeping the product sharp. If identical endings are essential, plan one shared tail and three openings with trim handles for an editor. Separate generations can vary.

## Produce only the agreed variants

1. Show the hooks, model, count (normally three stills and three clips) and storage choice together. Confirm before production. For persistent reuse explain that copies are permanent and accessible by link. With consent check `manage_creative_kit` for existing names and call its save operation with a new `name`, `kind: "product"`, fixed traits in `style_prompt`, `default_aspect_ratio: "9:16"` for vertical work and the original in `reference_image_urls` (10 MB maximum per image). Avoid replacing existing kits without approval. If declined, pass the source directly to the still stage.
2. For each authorized hook call `generate_image` with `nano-banana-3`, `kit_name` or `reference_image_urls: [source]`, the target `aspect_ratio` and a `prompt` describing only its opening pose. Compare the product to the original before animation.
3. Call `generate_video` per accepted still with its `first_frame_url`, matching ratio, `duration_seconds`, `generate_audio` as agreed and a timed `prompt` joining the hook to the common demo. Use `muse-video-2` for a guided start plus product kit, `seedance-2.6-flash` for a fixed start with **no kit or extra references**, or `pixverse-v7` with the still as required image guidance. Keep all three on one route.
4. Track hook → still ID → clip ID. Use `check_render_and_gallery({task_id})` after each suggested delay and advance only from completed `media[].url` of the right type. Report pending or failed stages separately. Never rerun completed variants to recover one failure.
5. Return labeled links and check the 0 s silhouette, 3 s handoff, hinge mechanics, sound timing and final label when accessible. Flag unverified elements and any required cuts. Leave the winning hook undecided until comparable viewing data exists.

If the host exposes separate kit tools, list before saving. Otherwise keep references in session when persistence is unavailable.
