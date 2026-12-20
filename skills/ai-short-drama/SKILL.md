---
name: ai-short-drama
description: "Direct a live-action dramatic scene (真人短剧、对话正反打、表演调度) with consistent cast, eyelines, natural pauses, native dialogue and shot-by-shot continuity."
---

# Live-Action AI Short Drama · 真人短剧

When `plan_visual_brief` accepts this skill’s slug, pass it as `skill`. Otherwise describe the task in `goal`.

Use the user's language and preserve exact spoken lines, names and dialect. Identify what A wants, what B conceals and the gesture that gives it away. Default to 9:16 for a phone drama. For writing only, deliver the scene and coverage plan without rendering or storage.

## Set the room and cast

- Call `plan_visual_brief` with `goal`, `format: "both"`, `needs_consistency: true` and `needs_audio: true` for spoken scenes. Confirm cast, coverage, render count and any persistence. Without tools return a ready-to-shoot plan.
- Use fictional performers or authorized likenesses. Record visible face shape, hair part, collar, sleeve length, prop hand and key light relative to the room. Keep emotional direction out of this identity description. With no still, plan a neutral `generate_image` portrait on `nano-banana-3` before scene frames.
- Explain that saved images are permanent and accessible to anyone with the links. If approved, check `manage_creative_kit` for existing names, then use its save operation per actor with a unique `name`, `kind: "character"`, these anchors in `style_prompt` and approved `reference_image_urls` (up to four, 10 MB each). Check before replacement. Use text-only anchors or session references if storage is declined.

## Shoot both sides

Draw an imaginary line between actors. Stay on one side until a visible move re-establishes geography. Example: A sits left facing right, B right facing left. The window behind A lights B's face. Keep that window fixed through the reverse. Match eye height and the cup handle at each cut.

| Edit | Coverage | Performance and sound |
|---|---|---|
| 0–2 s | Medium two-shot, table edge visible | A slides a key halfway across, kettle hum |
| 2–6 s | Over B's soft shoulder onto A looking right | A takes a breath, “你换锁了？” Hold after the question |
| 6–10 s | Reverse over A onto B looking left | B looks down first, slides it back, “昨天。” No smile |

Read each line at performance speed. Preserve a beat for listening. Shorten action or split coverage if speech runs over. Keep non-speakers silent, assign one named voice per line and carry the same room tone. Distinguish edit lengths from generation lengths. For a two-second insert render at least four seconds with handles and mark the trim.

## Produce coverage

1. Make each approved setup using `generate_image` with `nano-banana-3`, `prompt`, crop and the focal actor's `kit_name` or authorized image URLs in `reference_image_urls`. For two faces use ordered individual references and assign left/right explicitly. Check shoulder side and prop state.
2. Call `generate_video` per setup with the finished `first_frame_url` alone, `prompt` containing timed behavior, speech and ambience, `aspect_ratio` and `duration_seconds`. Omit kits and extra references. Use `seedance-2.6` for precise starts or `muse-video-2` for guided starts (4–30 s), `kling-v4.5-preview` for longer takes (4–45 s), or `veo-3.1` for 8 s at 9:16 or 16:9. For native dialogue set `generate_audio: true` except on Veo, where the flag must be omitted.
3. At every stage check `check_render_and_gallery({task_id})` after the advised delay. Only reuse completed `media[].url` of the right type. Return shot links, IDs and trim notes. Report unfinished or failed shots without a duplicate submission. If reviewable, compare mouth onset, pauses, voice identity, gaze and light across cuts. Flag anything unverified.

If the host exposes separate kit tools, list before saving. Otherwise keep references in session when persistence is unavailable.
