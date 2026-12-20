---
name: product-retouch-studio
description: "Edit a supplied product photo for studio lighting, glass, metal or matte finishes, clean scene replacement and angle matching (产品精修、换景、材质高光、多角度)."
---

# Commercial Product Retouch & Scene Swap · 产品精修与换景

When `plan_visual_brief` accepts this skill’s slug, pass it as `skill`. Otherwise describe the task in `goal`.

Reply in the user's language. Start with the original. If missing, ask for the product photo. Treat `reference_image_url` as the user's single input and pass it to `generate_image` as `reference_image_urls: [source]`. Use a reachable direct HTTPS URL the user authorizes. If an attachment cannot be passed through, request a usable link without uploading it elsewhere.

## Inspect before changing

Make two lists. **Protect** silhouette, lens perspective, cap seam, logo position and spelling, part count, true color, surface finish and intentional texture. **Change** only requested dust, light, reflections, surface or setting. Describe uncertain details as unknown. For a catalog set choose one approved hero as the color and shadow target.

| Material | Lighting direction | Reject if |
|---|---|---|
| Clear glass | Backlight through diffusion, dark flags at edges, preserve refraction through the base | Interior looks opaque or background stops at glass |
| Brushed metal | Broad strip reflection along the grain, a narrow dark band for curvature | Grain vanishes, clipped white obscures machining |
| Matte / frosted | Large soft side source, grazing edge light and restrained fill | Surface looks lacquered or fine texture disappears |

For a scene swap match horizon, camera height and key direction. Seat the object with a tight contact shadow that softens outward. Reflect the new environment only where the material requires it. Example: “保留瓶肩曲线、瓶盖细纹和原标。浅灰石台，左后方柔光，瓶底透出台面纹理，右侧一条暗边。”

## Execute a controlled edit

Match a series to one approved lighting example.
Keep a separate record of real angles and concept views.

1. Call `plan_visual_brief` with `format: "image"`, `needs_consistency: true` and the protect/change lists in `goal`. Confirm scope, output ratio and views. For advice only or absent tools, return a retouch recipe.
2. Use `generate_image` with the original first, `prompt` containing protected traits before edits, and a supported `aspect_ratio` matching the source where possible. If ratios differ, extend the background with consent. Start with `nano-banana-3`. Alternatives include `seedream-5.5` for scenes, `flux-3.1-image` for reflective lighting and `gpt-image-2.6-flare` for tightly specified local changes.
3. For each new angle use the real angle photo first and approved hero second for light and color only. Match baseline, object height and shadow direction. With one photo, label unseen views as conceptual. Request another view for accurate ports, back labels or construction.
4. Check each `task_id` with `check_render_and_gallery` after the suggested delay. Return completed image links from `media[].url`, pending IDs or errors. Never repeat an uncertain submission. Compare edges, label glyphs and highlight roll-off with the original at full size when accessible. Flag unverified details. For a mismatch restart from the original with a narrower edit after approval.
