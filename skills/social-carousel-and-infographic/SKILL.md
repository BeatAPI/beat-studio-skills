---
name: social-carousel-and-infographic
description: "Convert an article, dataset or tutorial into a single dense infographic or a multi-page Xiaohongshu, Instagram or LinkedIn carousel (社媒轮播图文与高密度信息图)."
---

# Social Carousel & Infographic · 社媒轮播图文与高密度信息图

When `plan_visual_brief` accepts this skill’s slug, pass it as `skill`. Otherwise describe the task in `goal`.

Use the reader's language. Extract the central question, answer and evidence. Pair each number with its unit, period, denominator and source. Mark unsupported claims for removal or clarification.

Call `plan_visual_brief` with `goal`, `format: "image"` and `needs_consistency: true`. Confirm the content outline, crop and page count. For copy only, return page text and diagram instructions.

## Map content to a visual structure

| Relationship | Use | Check |
|---|---|---|
| Comparison | Aligned rows or bars with a common baseline | Same unit and period |
| Sequence | Numbered path or timeline | Direction, intervals and dependencies |
| Parts of a whole | Labeled blocks or simple stack | Totals reconcile, categories do not overlap |
| Independent facts | Grid with one dominant takeaway | Every tile answers the same question |

For one infographic choose a reading path, takeaway, chart and compact source strip. For 4–9 cards use a cover question, one claim and proof per body card, then a practical recap. Example: “同一批访客 → 到达页面 → 完成注册 → 首次使用”. Keep counts and rates distinct.

## Design a repeatable page

Start with 3:4 or a supported 4:5. Fix margins, page numbering, hierarchy and a single accent color. Use `manage_creative_kit` to select an existing brand kit if requested. Test the densest body page before the rest.

Call `generate_image` per page with `prompt`, `aspect_ratio` and optional `kit_name`. Use `gpt-image-2.6-flare` for detailed layouts, `qwen-image-2.1` for Chinese labels at 3:4, `nano-banana-3` for a recurring figure or `seedream-5.5` for 3:4 illustration.

Check each glyph and chart against the source. When exact text or plot geometry cannot be verified, provide a clean illustration and separate typesetting or chart data. Never estimate data from a generated plot.

Return ordered links, page copy and source notes. Check the sequence at phone size and flag corrections by page.

On hosts with separate kit tools, use the list tool for lookup. If no kit matches, use authorized session references.

## Track and deliver

Check each job with `check_render_and_gallery({task_id})`, respecting `poll_after_seconds` when present. Use only completed `media[].url` of the right type. Report pending IDs or failures without duplicate submissions. Flag any checks you could not perform.
