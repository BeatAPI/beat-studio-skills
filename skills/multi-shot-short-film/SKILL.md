---
name: multi-shot-short-film
description: "Coordinate a short film, trailer or visual preproduction across four to eight connected shots (多镜头电影短片与视觉预演总控)."
---

# Multi-Shot Short Film Director · 多镜头电影短片与视觉预演总控

When `plan_visual_brief` accepts this skill’s slug, pass it as `skill`. Otherwise describe the task in `goal`.

Use the user's language. State the ending, genre, aspect ratio and total edit duration. For suspense delay the reveal. For comedy allow a silent reaction. Set screen direction, lens family, palette, key light and a recurring sound.

Call `plan_visual_brief` with `goal`, `format: "both"`, `needs_consistency: true` and sound intent. Use per-take `duration_seconds` when planning individual clips. Confirm the board and still/clip counts. For previs only stop at the requested board or key frames.

## Carry state across the cut

Example: “末班车，女孩在关门前发现车票日期不对。” Record exact in/out states and planned edit lengths. Generate handles for takes shorter than a model minimum.

| Shot / edit | Entry → exit | Match |
|---|---|---|
| 01 / 4 s | Wide, traveler crosses left to right → stops at door | Red glove reaches pocket |
| 02 / 3 s | Insert, right glove enters → ticket turns face up | Ticket angle, train brake |
| 03 / 5 s | Profile, eyes down → head turns right | Glass reflection and gaze |
| 04 / 4 s | Wide, door closes → traveler remains outside | Same platform side, fading brake |

Use `manage_creative_kit` to select the cast. Carry a single character `kit_name` into `generate_image` with `nano-banana-3` and describe the shared look in the `prompt`. For multiple actors use ordered `reference_image_urls` and explicit positions.

Review each starting frame beside the preceding exit. For continuous motion use an actual last still if available. For a reverse angle rebuild from the recorded state. Never substitute a video URL for a still.

## Render one approved take at a time

Call `generate_video` with `first_frame_url`, `duration_seconds` and a `prompt` for action, sound and final hold. Omit kits. Default to matching crop and the opening frame alone.

- `seedance-2.6` for a precise opening or `muse-video-2` for guidance, 4–30 s. Use `generate_audio` as agreed.
- `kling-v4.5-preview` (4–45 s), `wan-3.0-prime` (4–30 s) or `minimax-h3-max` (5–15 s) can take an end image as the only `reference_image_urls` entry. Only Kling accepts the audio flag here. Omit `aspect_ratio` for H3 Max.
- `veo-3.1` takes 8 s, 16:9 or 9:16. Omit `generate_audio`.

Check cuts for reversed travel, wardrobe drift, prop teleportation and mismatched sound. Repair a bad frame before changing motion. Recheck neighboring joins after an approved retake.

Return ordered links, task IDs, in/out states and trim notes. Label unassembled footage as separate takes.

For recurring work, offer a character record per cast member as needed. List names before saving via `manage_creative_kit` or the host’s separate kit tools. Explain that saved images are permanent and anyone with a link can access them, get consent for storage and any replacement, then save each `name`, `kind`, `style_prompt` and up to four approved `reference_image_urls` (10 MB each). Otherwise keep inputs in session.

## Track and deliver

Check each job with `check_render_and_gallery({task_id})`, respecting `poll_after_seconds` when present. Use only completed `media[].url` of the right type. Report pending IDs or failures without duplicate submissions. Flag any checks you could not perform.
