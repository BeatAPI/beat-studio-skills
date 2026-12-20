---
name: beat-studio-setup
description: "Check a new Beat Studio connection and guide a first image or clip. Use for setup, troubleshooting access, or an open-ended first project (连接检查、第一次用、能做什么)."
---

# Beat Studio Setup · 快速上手

On the first setup turn call `get_account_status({})` once. Report connection status only. If unavailable, guide sign-in through the host. Keep credentials and account history out of the conversation.

## Choose a direction

Use the user's language. Skip the menu for a specific brief. Otherwise offer five choices and ask for a number and subject, e.g. “2，给一件外套拍上架图”. Show only the matching options next.

1. **Characters & IP · 角色资产与 IP 衍生**
2. **E-commerce & Commercial Photography · 电商与商业摄影**
3. **Brand, Social & Infographics · 品牌视觉、社媒图文与信息图**
4. **Video Ads & Adaptations · 广告营销与爆款视频复刻**
5. **Film, Drama & Visual Storytelling · 影视导演、漫剧与长序列叙事**

## Route by the requested result

| # | Deliverable | Skill |
|---|---|---|
| 1 | Character Turnaround & Expression Sheet · 角色三视图与表情设定表 | `character-turnaround-sheet` |
| 1 | IP Merch & Animated Stickers · IP 潮玩盲盒与动态表情包 | `ip-merch-and-stickers` |
| 1 | Photo Restyler & Realism Finisher · 照片跨画风转绘与去 AI 味精修 | `photo-style-restyler` |
| 2 | E-Commerce Hero Poster · 单张卖点海报或横幅 | `ecommerce-poster` |
| 2 | Commercial Product Retouch & Scene Swap · 产品精修与换景 | `product-retouch-studio` |
| 2 | E-Commerce Photoshoot & Listing Suite · 白底主图与 6–8 张上架图组 | `ecommerce-listing-suite` |
| 2 | Virtual Try-On & Studio Lookbook · 虚拟模特试穿与影棚打光写真 | `model-tryon-and-lookbook` |
| 3 | High-CTR Video & Social Cover · 爆款封面 | `viral-cover-design` |
| 3 | Brand Visual Kit & Mockups · 品牌视觉套件与样机系统 | `brand-visual-kit` |
| 3 | Social Carousel & Infographic · 社媒轮播图文与高密度信息图 | `social-carousel-and-infographic` |
| 3 | Reference Poster Remix · 参考海报视觉系统与艺术排版复刻 | `reference-poster-remix` |
| 4 | Three-Hook Product Video Ads · 单图纯产品 3 钩子 | `product-video-ads` |
| 4 | Adapt a Reference Ad · 拆参考广告复刻 | `adapt-reference-ad` |
| 4 | UGC Presenter Video · 真人口播种草 | `ugc-presenter-video` |
| 4 | Animate a Photo & Match Endpoints · 静图活化、首尾帧运镜与广告变体 | `animate-photo-to-video` |
| 5 | Cinematic 4D Storyboard Director · 单镜四维运镜（≤15 秒） | `cinematic-4d-storyboard` |
| 5 | AI Anime & Manju Studio · 短漫剧 | `ai-anime-manju` |
| 5 | Live-Action AI Short Drama · 真人短剧 | `ai-short-drama` |
| 5 | Multi-Shot Short Film Director · 4–8 镜连贯短片或预告片 | `multi-shot-short-film` |
| 5 | Comics, Webtoons & Manga Pages · 知识漫画、条漫与连载漫画页 | `comic-and-manga-pages` |

## Make the first result

If installed, load just the selected skill and carry forward the source assets, scope, approvals and existing IDs. Otherwise follow this short path. Do not submit from both paths.

1. Ask only for essential missing material such as the real item for an edit. For ideas alone deliver the written plan.
2. Call `plan_visual_brief` with `goal`, `format` (`image`, `video` or `both`), and the chosen `skill` only if its slug is accepted. For a clip specify `duration_seconds` and `needs_audio`. Confirm the subject, action, crop and number of outputs.
3. For a still use `generate_image` with `muse-image-2`, `prompt` and `aspect_ratio`. For an edit use `nano-banana-3` and authorized HTTPS sources in `reference_image_urls`.
4. For a clip use `generate_video` with `muse-video-2`, a timed `prompt`, ratio, duration and `generate_audio` as agreed. A completed `first_frame_url` guides Muse. Use `seedance-2.6` with the frame alone for a precise start.
5. Check each submission with `check_render_and_gallery({task_id})` after the advised delay. Use only completed `media[].url` of the requested type. Return links or pending IDs and errors without repeating a submission.
