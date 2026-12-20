---
name: reference-poster-remix
description: "Analyze a supplied event, exhibition or editorial poster and apply its design principles to a new subject (参考海报视觉系统与艺术排版复刻)."
---

# Reference Poster Remix · 参考海报视觉系统与艺术排版复刻

When `plan_visual_brief` accepts this skill’s slug, pass it as `skill`. Otherwise describe the task in `goal`.

Use the user's language. Ask for a visible reference, new theme, exact copy, date, venue and destination size as relevant. With a verbal description label inferred choices. Keep source artwork, names and logos out of the new design unless explicitly supplied for reuse.

Call `plan_visual_brief` with `format: "image"` and the new content as `goal`. Confirm the layout and number of versions. For analysis only, return the measured rules and a text sketch.

## Extract rules, then recompose

| Layer | Record | Translate |
|---|---|---|
| Grid | Columns, shared edges and blank areas | Rebuild alignment around the new focal point |
| Type | Size ratio, line breaks and reading direction | Fit the new language without stretching glyphs |
| Color | Paper, dominant ink, accent role | Map to the new subject's palette |
| Surface | Grain size, halftone or torn edges | Apply texture to imagery and keep fine type crisp |

Example: “把六栏网格改成左两栏竖排标题，右四栏放原创潮汐等高线。保留纸白和单色网点，底部单列日期。” Sketch the new silhouette before matching texture.

## Proof the design

Call `generate_image` with the translated rules in `prompt`, target `aspect_ratio` and only authorized assets in `reference_image_urls`. Use `flux-3.1-image` for single-ink contrast, `mj-v9` for a conceptual motif or `seedream-5.5` for collage.

Choose `gpt-image-2.6-flare` for typeset proofs or `nano-banana-3` for controlled substitutions. For a series, use `manage_creative_kit` to select an existing brand kit or repeat the written grid rules.

Compare headline order at thumbnail size and fine text at full size. If lettering fails, supply a clean plate with exact copy, line breaks and placement percentages for overlay.

Return the proof, design rules, what changed and any unverified event details.

On hosts with separate kit tools, use the list tool for lookup. If no kit matches, use authorized session references.

## Track and deliver

Check each job with `check_render_and_gallery({task_id})`, respecting `poll_after_seconds` when present. Use only completed `media[].url` of the right type. Report pending IDs or failures without duplicate submissions. Flag any checks you could not perform.
