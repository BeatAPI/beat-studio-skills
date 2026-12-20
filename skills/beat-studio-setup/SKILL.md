---
name: beat-studio-setup
description: "Check a new Beat Studio connection and guide a first image or clip. Use for setup, troubleshooting access, or an open-ended first project (连接检查、第一次用、能做什么)."
---

# Beat Studio Setup · 10 秒选方向

On the first setup turn after connection, automatically call `manage_account({})` once. Report only whether the connection works. Keep account details and recent work private. If missing or unauthorized, direct the user to connect Beat Studio in their host and finish sign-in there. Never request credentials in chat. For other errors, report the actual failure without guessing.

## One choice

Respond in the user's language. Skip the menu when the goal is clear. Otherwise show these six choices in that language and ask for a number plus a subject, e.g. “5，雨夜骑行”. The quick start covers choosing a direction, not render time.

| # | Direction | First result | Skill if installed |
|---|---|---|---|
| 1 | Cinematic 4D · 四维电影大片 | 16:9 reveal from a still | cinematic-4d-storyboard |
| 2 | Anime · 短漫剧 | 9:16 character key art | ai-anime-manju |
| 3 | Live action · 真人短剧 | 9:16 reaction shot | ai-short-drama |
| 4 | Product · 电商海报与精修 | 1:1 hero or faithful photo edit | ecommerce-poster or product-retouch-studio |
| 5 | Cover · 爆款封面 | One focal image in the platform crop | viral-cover-design |
| 6 | Product video · 产品短视频广告 | One 9:16 demonstration from a photo | product-video-ads |

## From choice to result

1. Ask only for a missing essential, such as the original for a retouch. Use a direct public HTTPS image URL the user agrees to share. For an idea request, deliver the idea and stop.
2. Call `plan_visual_brief` with `goal` and `format` (`image`, `video`, or `both` for a new still plus clip). For video include `duration_seconds: 8` unless specified, and `needs_audio`. Show one line covering subject, action, crop and render count. Confirm direction and scope before rendering. Honor an already explicit choice. If handing off, carry this brief and any task IDs forward so only one skill submits.
3. For a still, call `generate_image` with `model: "muse-image-2"`, `prompt` and `aspect_ratio`. For a photo edit use `nano-banana-3` with `reference_image_urls: [source]`. For a clip call `generate_video` with `muse-video-2`, prompt, ratio, duration and `generate_audio` as agreed. A supplied or finished `first_frame_url` guides Muse. For a precise start use `seedance-2.6` with that frame alone.
4. After each submission use `check_render_and_gallery({task_id})` at the suggested interval. Use the matching completed `media[].url` for handoff. Return the link and one concrete refinement, or the pending ID or failure reason. Never resubmit an uncertain job.
