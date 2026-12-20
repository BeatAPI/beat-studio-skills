---
name: ai-anime-manju
description: "Build original anime shorts and motion comics (短漫剧、动态漫、动画分镜) with a repeatable drawing style, character sheets, dialogue beats and animated shots."
---

# AI Anime & Manju Studio · 短漫剧

When `plan_visual_brief` accepts this skill’s slug, pass it as `skill`. Otherwise describe the task in `goal`.

Work in the user's language. Preserve dialogue verbatim. Reduce a scene to desire → obstacle → changed decision. Identify what must stay hidden until the turn. For a script or board request return the written plan only.

## Draw one character consistently

1. Call `plan_visual_brief` with the scene as `goal`, `format: "both"`, `needs_consistency: true` and the audio intent. Confirm the look, frame count, clip count and any kit storage before production. If tools are absent, supply prompts and shot notes.
2. Separate **fixed** line weight, shadow steps, palette, head-to-body ratio, silhouette and asymmetric details from **variable** expression, pose and weather. Example lock for Lan: charcoal outer contour, thin interior lines, two-tone cel shadows, muted teal coat, amber triangular pin on her left collar, blunt chin-length fringe.
3. Reuse an approved sheet if available. Otherwise use `generate_image` with `muse-image-2` for a design from text or `nano-banana-3` with `reference_image_urls` for supplied drawings. Request a 16:9 sheet showing front, left profile and back at equal scale on one baseline, neutral pose, flat light, no captions. Check hair length, pin side, hem and proportions. Correct only the drifting view.
4. Once the design and reuse are approved, check `manage_creative_kit` for existing names and call its save operation with a distinct `name`, `kind: "character"`, fixed traits as `style_prompt`, story crop as `default_aspect_ratio` and the approved sheet in `reference_image_urls`. Explain before consent that copies are permanent and accessible by link (up to four images, 10 MB each). Never silently replace a name. If declined, carry the lock in-session.
5. Generate a **single** opening illustration per approved shot using `kit_name` or the supplied reference. Specify one character instance and no panels. Keep the turnaround out of the video frame.

## Stage tension

For 9:16 stack gaze above object, cut on a gesture, then hold the reaction. For 16:9 establish the distance between characters first and let a gesture cross the empty space. Keep a caption lane clear. Example for an eight-second take:

| Time | Drawing and movement | Dialogue / emotion |
|---|---|---|
| 0–2 s | Lan grips a sealed letter at chest level | Offscreen “拆开呀。” · pressure |
| 2–5 s | Thumb slips under flap, stops, eyes lift | Paper crease, one breath · doubt |
| 5–8 s | Hand withdraws, envelope stays sealed | Lan quietly “邮戳是明天的。” · dread |

Animate the hand and eyes while holding contour and background stable. Use `generate_video` with a timed `prompt`, `aspect_ratio`, `duration_seconds`, approved `first_frame_url` and `generate_audio` as requested. Choose `seedance-2.6` for a precise opening (4–30 s), `muse-video-2` for guided motion (4–30 s), or `happywan` for a sustained scene (4–45 s). Use the single shot image alone, without extra references or kit, and repeat the style in words.

After **each** render use `check_render_and_gallery({task_id})` at the suggested interval. Advance only with the matching completed `media[].url`. Return the kit name if saved, board and links. Report pending IDs or failed stages without resubmitting. Check for extra figures, mirrored details, flickering shadows and wrong speakers where playback is available.

If the host exposes separate kit tools, list before saving. Otherwise keep references in session when persistence is unavailable.
