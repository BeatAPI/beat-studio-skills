---
name: brand-visual-kit
description: "Create a visual identity from a brand name or brief and apply it to packaging, stationery and digital mockups (品牌视觉套件与样机系统)."
---

# Brand Visual Kit & Mockups · 品牌视觉套件与样机系统

When `plan_visual_brief` accepts this skill’s slug, pass it as `skill`. Otherwise describe the task in `goal`.

Reply in the user's language. Confirm exact spelling, audience, strongest association, forbidden motifs and smallest placement. If a mark exists, preserve its geometry. For a new identity propose two different silhouette ideas in words first.

Call `plan_visual_brief` with `goal`, `format: "image"` and `needs_consistency: true`. Agree on directions, sample surfaces and output count. For a brief only, return the specification.

## Establish the master

1. Call `generate_image` with a square `aspect_ratio`, `prompt` and authorized `reference_image_urls` when present. Try `muse-image-2` for concepts or `flux-3.1-image` for a flat one-ink symbol. Check reversal on dark ground and readability at 24 px.
2. Define primary, accent, neutral and background colors as target hex values. Assign headline and body roles, spacing unit, clear space and minimum-size test. Use `gpt-image-2.6-flare` for a labeled board and proofread the wordmark.
3. Example: “书店标志以书脊缺口作识别点。留白至少一个缺口宽，橙色只用在页签。” Test the rule on a narrow spine before approving it.

## Persist and apply

Use `manage_creative_kit` to list names. Explain that saved images are permanent and accessible by link. With consent save a distinct `name`, `kind: "brand"`, the visual rules as `style_prompt` and approved master URLs in `reference_image_urls` (up to four, 10 MB each). Confirm replacements explicitly. Otherwise reuse the master in session.

Use `nano-banana-3` with `kit_name` or the master reference to make one approved application at a time.

| Placement | Check |
|---|---|
| Card and carton | Baseline, clear space and folds |
| Cup | Curvature follows the surface without a second logo |
| Web hero | Side crop preserves the mark and leaves space for live type |

Deliver the palette and type rules as text alongside links. Separate raster concepts from vector artwork and call out exact color or lettering that still needs production proofing.

If the host exposes separate kit tools, list before saving. Otherwise keep references in session when persistence is unavailable.

## Track and deliver

Check each job with `check_render_and_gallery({task_id})`, respecting `poll_after_seconds` when present. Use only completed `media[].url` of the right type. Report pending IDs or failures without duplicate submissions. Flag any checks you could not perform.
