---
name: viral-cover-design
description: "Design a high-contrast thumbnail or social cover (爆款封面、视频缩略图、小红书首图) with one visual question, expressive subject and crop-safe headline for YouTube, Xiaohongshu, Douyin or Reels."
---

# High-CTR Video & Social Cover · 爆款封面

When `plan_visual_brief` accepts this skill’s slug, pass it as `skill`. Otherwise describe the task in `goal`.

Match the user's language. Read the title and identify the payoff viewers actually see. Pick a moment one beat before it. For “Can a desk fit in this bag?” show a folded leg entering the open bag. The cover can say “装得下？” while the title supplies context. Never imply a result absent from the content or promise a click rate.

## Design at thumbnail size

- Pick **one** dominant silhouette and one clue. Place an eye or decisive edge near a thirds intersection. Direct gaze, hands and diagonals toward the clue. If a face helps, specify a credible reaction such as one raised brow and a glance down. A clear object can carry the cover alone.
- Separate subject from background in brightness first, hue second. Try a warm rim against deep blue. Remove bright competing corners. Reserve uncluttered space opposite the face.
- Use exact approved headline text. As a starting point try 2–5 words or 4–8 Chinese characters across at most two lines. For precise lettering request a clean image and return an overlay box, line breaks and contrast color.

| Surface | Crop | Placement test |
|---|---|---|
| YouTube | 16:9 | Face on left third, clue on right, keep lower right clear for time badge |
| Xiaohongshu · 小红书 | 3:4 | Headline above subject, keep face and clue together in the middle |
| Douyin / Reels | 9:16 | Protect the central square for preview crops, avoid right controls and bottom caption area |

## Render and compare

For a series, hold the headline position and margin constant while the focal image changes.
Keep key text away from the crop edges in every variant.

1. Call `plan_visual_brief` with `format: "image"` and `goal` covering the payoff, moment, ratio and copy. Present a one-line composition. For concepts only or missing tools, return the layout and prompt. Confirm direction and count before rendering.
2. Call `generate_image` with the chosen `aspect_ratio`, `prompt` and authorized stills as `reference_image_urls` when available. Use `nano-banana-3` for a supplied frame, `flux-3.1-image` for graphic silhouettes, `muse-image-2` for an original scene or `seedream-5.5` for a stylized portrait. Keep identity and product details intact.
3. Use `check_render_and_gallery({task_id})` after the indicated delay. Link the completed image from `media[].url`. Return pending ID or error without duplication. When visible, preview at 160 px wide and in grayscale. Can a viewer name the subject and the question in one glance? Check glyphs and crop edges. Flag checks you cannot perform.
4. For requested A/B versions change **one** variable, e.g. gaze toward camera versus toward the bag. Keep text, crop and lighting fixed. Report the hypothesis and reserve performance conclusions for observed results.
