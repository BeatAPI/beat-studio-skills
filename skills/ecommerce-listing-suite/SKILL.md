---
name: ecommerce-listing-suite
description: "Build a coordinated product listing gallery for Amazon, Shopify, Taobao or a storefront from one to three photos (电商成套棚拍与上架图组)."
---

# E-Commerce Photoshoot & Listing Suite · 电商成套棚拍与上架图组

When `plan_visual_brief` accepts this skill’s slug, pass it as `skill`. Otherwise describe the task in `goal`.

Work in the user's language. Gather the SKU, target placement, real photographs, contents, verified dimensions and supported benefits. Mark missing views or facts. A single banner belongs in the poster workflow.

Call `plan_visual_brief` with `goal`, `format: "image"` and `needs_consistency: true`. Confirm the shot list, ratios and file count. For planning only, return this table filled with available evidence.

## Build the gallery in viewing order

| Slot | Viewer question | Frame and evidence |
|---|---|---|
| 01 | What is included? | 1:1 white hero, actual contents only, no added lettering |
| 02 | How is it built? | Match a supplied angle, preserve ports and fasteners |
| 03 | How does it work? | One detail crop and one supported benefit |
| 04 | Will it fit? | Orthogonal view, supplied units and endpoints, omit unknown dimensions |
| 05 | Where is it used? | Plausible scale, contact shadow, props clearly separate |
| 06 | What connects the details? | Wide A+ or detail module with room for adjacent copy |

## Shoot and compare

Use `manage_creative_kit` to list and reuse the matching product. Before saving, explain that saved images are permanent and anyone with a link can access them and obtain consent including any replacement. Save `kind: "product"`, unique `name`, silhouette, material and label rules in `style_prompt` and approved `reference_image_urls` (up to four, 10 MB each). Otherwise use source photos in session.

Call `generate_image` once per approved slot with `prompt`, `aspect_ratio` and `kit_name` or direct references. Establish camera height, key direction and base shadow on 01 with `nano-banana-3` before the set. Use `flux-3.1-image` for material details, `gpt-image-2.6-flare` for diagrams or `seedream-5.5` for context.

For 02 prioritize the real angle over a generic kit. Never infer rear construction from a front shot. Example: “只展示实拍可见的折叠轴，尺寸箭头留空，等待实测。”

Return ordered links, omitted slots and reasons. Compare color, part count, label spelling and unit conversions across the set.

If the host exposes separate kit tools, list before saving. Otherwise keep references in session when persistence is unavailable.

## Track and deliver

Check each job with `check_render_and_gallery({task_id})`, respecting `poll_after_seconds` when present. Use only completed `media[].url` of the right type. Report pending IDs or failures without duplicate submissions. Flag any checks you could not perform.
