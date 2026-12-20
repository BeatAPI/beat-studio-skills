---
name: character-turnaround-sheet
description: "Design a reusable character model sheet for games, series or mascots before scripting a scene (角色三视图与表情设定表)."
---

# Character Turnaround & Expression Sheet · 角色三视图与表情设定表

When `plan_visual_brief` accepts this skill’s slug, pass it as `skill`. Otherwise describe the task in `goal`.

Reply in the creator's language. Start with an original description or authorized drawing. Record head-to-body ratio, eye spacing, hair mass, clothing seams and which side carries each identifying mark. Distinguish unseen details from confirmed ones.

Call `plan_visual_brief` with `goal`, `format: "image"` and `needs_consistency: true`. Confirm the design, sheets and optional detail crops. For design notes only, return the following specification.

## Separate construction from acting

| Sheet | Draw | Check |
|---|---|---|
| A · 三视图 | 16:9, front, left profile, back, neutral stance, even light | Same crown, shoulder, hip and sole lines, no perspective exaggeration |
| A+ · 补充角度 | Three-quarter view and enlarged fastening if needed | Collar overlap and attachment side survive rotation |
| B · 表情 | Three columns by two rows, frontal busts at one scale | Neutral, joy, doubt, anger, fear, relief remain the same person |

Use `generate_image` with a sheet-specific `prompt` and `aspect_ratio`. Start with `muse-image-2` for an original concept or `seedream-5.5` for painterly styling. Use `nano-banana-3` with approved sources in `reference_image_urls` for repeated views, or `gpt-image-2.6-flare` for a labeled grid.

Check A before B. Use the accepted face as B's reference and vary only brows, eyelids, cheeks and mouth. Example: “左耳缺口只在能看到左耳的视角出现。惊讶时抬眉，眼距不变。”

## Reuse the approved design

Use `manage_creative_kit` to list names before saving. Explain that images become permanent copies accessible by link. Obtain consent for the chosen name and any replacement.

Save with `kind: "character"`, `name`, fixed traits in `style_prompt` and approved sheet URLs in `reference_image_urls` (up to four, 10 MB each). Without storage, keep the description in session.

Return a numbered sheet index, links, unresolved views and the saved `kit_name` if confirmed. For a later scene request a single pose so the sheet grid stays out of frame.

If the host exposes separate kit tools, list before saving. Otherwise keep references in session when persistence is unavailable.

## Track and deliver

Check each job with `check_render_and_gallery({task_id})`, respecting `poll_after_seconds` when present. Use only completed `media[].url` of the right type. Report pending IDs or failures without duplicate submissions. Flag any checks you could not perform.
