---
name: ecommerce-poster
description: "Design a single product-benefit poster, storefront banner or campaign image (单张卖点海报、店铺横幅、活动单图). For a set of 6–8 listing photos with a white-background hero, dimensions and A+ content, use ecommerce-listing-suite."
---

# E-Commerce Hero Poster · 电商海报

When `plan_visual_brief` accepts this skill’s slug, pass it as `skill`. Otherwise describe the task in `goal`.

Reply in the user's language. Extract the exact item, placement, viewer’s question, one supported benefit and approved copy. Ask for a real product reference when fidelity matters. If the task is only cleanup of an existing photo, preserve its framing and use a retouch workflow.

## Build the hierarchy

Turn the benefit into something visible. For a folding desk lamp, show the hinge and its compact folded outline beside a notebook. Keep the lamp brightest, the hinge legible, the notebook subordinate. Never invent measurements, certification marks, accessories or performance.

Use these as working layouts. Follow the actual channel template and category requirements when available.

| Placement | Starting crop | Composition and type |
|---|---|---|
| Campaign image · 活动单图 | 1:1 | Show one feature and reserve a clear corner for the event title |
| Shopify | 1:1 grid or 16:9 banner | Match sibling image scale. For a banner place product on the right, leave left 40% quiet for live text. Recompose mobile separately |
| Xiaohongshu · 小红书 | 3:4 | Upper quarter for a short headline, hand or familiar object below for scale |
| Douyin shop · 抖音电商 | 1:1 tile or 9:16 story | Center the identifying feature. Leave right rail and bottom fifth clear for interface overlays |

For posters start with an 8% inner text margin. Choose **overlay** for exact typography, leaving a low-detail field and returning copy with coordinates. For **in-image type** quote the exact string once, specify line breaks, contrast and location. Preserve Chinese glyphs and punctuation. Drop supporting copy before shrinking the headline.

## Make and review

Use `list_creative_kits({})` to select an existing product or brand kit when requested. Pass one `kit_name` to the image tool.

1. Call `plan_visual_brief` with `format: "image"`, `goal` describing layout and `needs_consistency: true` for a real item. Return a layout only if requested or tools are unavailable. Confirm one composition, type mode and target crop before rendering.
2. Call `generate_image` with `model`, `aspect_ratio`, direct HTTPS sources in `reference_image_urls` if supplied, and `prompt` in this order: protected product traits, placement, visible evidence, light, text zone and exclusions. Start with `nano-banana-3` for referenced items. Consider `seedream-5.5` for a styled setting, `gpt-image-2.6-flare` for a detailed type brief or `flux-3.1-image` for graphic lighting. Use one model per approved design.
3. Check `check_render_and_gallery({task_id})` at the advised interval. Return the completed image from `media[].url`, or pending ID or error without resubmission. Inspect product geometry, color and label against the source, then read every glyph at mobile size if possible. Flag unverified text. If type fails, propose a clean plate with the original copy as a separate layer.

If no kit matches, use authorized session references.
