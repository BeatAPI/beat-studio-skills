---
name: comic-and-manga-pages
description: "Draw static four-panel explainers, vertical webtoons or serialized manga pages with recurring characters (知识漫画、条漫与连载漫画页)."
---

# Comics, Webtoons & Manga Pages · 知识漫画、条漫与连载漫画页

When `plan_visual_brief` accepts this skill’s slug, pass it as `skill`. Otherwise describe the task in `goal`.

Match the reader's language. Get the lesson, script or chapter, intended age group and reading direction. For educational material separate verified facts from metaphor. For fiction track what the reader knows before each turn.

Call `plan_visual_brief` with `goal`, `format: "image"` and `needs_consistency: true`. Agree on page count, panel density and lettering method. For scripting only deliver a panel map and dialogue.

## Choose the reading path

- Four panels: establish a question, try an idea, show the consequence, then reveal the principle.
- Vertical strip: one action per screen, short gutters for rapid replies and a larger pause before the turn. Render numbered sections within supported ratios.
- Serial page: choose right-to-left or left-to-right explicitly. Place the first speaker on the leading side. Reserve the reveal for the next page.

Example · 水滴从哪里来？ Draw the same cold glass on a dry table in each panel.

| Panel | Drawing | Lettering |
|---|---|---|
| 1 | Child sees droplets outside | “杯子漏了？” |
| 2 | Wipe the outside dry | Small sound effect beside cloth |
| 3 | New beads form above the waterline | Silent close-up |
| 4 | Adult points to air near the cold surface | “空气里的水蒸气遇冷，凝成了小水滴。” |

## Draw and letter

Use `manage_creative_kit` to select the recurring character. Carry one `kit_name` or approved `reference_image_urls` into `generate_image`. Repeat line weight, shadow shapes, costume and palette in each `prompt`. Keep panel numbers in production notes.

Use `muse-image-2` for an original cast, `nano-banana-3` for recurring poses, `seedream-5.5` for painted backgrounds or `gpt-image-2.6-flare` for a lettered page. Test one 3:4 page before continuing.

Trace the eye path panel by panel. Check tails point to the right speaker, bubbles avoid faces, hands keep props and captions match evidence. If exact text fails, supply a clean page with separate dialogue keyed to panel and position.

Return ordered pages, transcript and a continuity note for the next installment.

For recurring work, offer a character record per cast member as needed. List names before saving via `manage_creative_kit` or the host’s separate kit tools. Explain that saved images are permanent and anyone with a link can access them, get consent for storage and any replacement, then save each `name`, `kind`, `style_prompt` and up to four approved `reference_image_urls` (10 MB each). Otherwise keep inputs in session.

## Track and deliver

Check each job with `check_render_and_gallery({task_id})`, respecting `poll_after_seconds` when present. Use only completed `media[].url` of the right type. Report pending IDs or failures without duplicate submissions. Flag any checks you could not perform.
