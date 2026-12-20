# Beat Studio Skills

[BeatAPI](https://beatapi.io) · [Beat Studio MCP](https://studio.beatapi.io/mcp) · [Manifest](skills-manifest.json) · [MIT](LICENSE)

**20 creative workflows across five studios, plus [Beat Studio Setup · 快速上手](skills/beat-studio-setup/SKILL.md).** Start with a photo, a script or an idea. Choose the result you want, review the plan and track each render by task ID. Instructions support English and Chinese.

```sh
npx skills add BeatAPI/beat-studio-skills
```

**Try it in ChatGPT** · Connect Beat Studio, select it in chat and describe the output. If your host has an earlier bundle, attach the relevant `SKILL.md` from the table. Installing locally does not change the hosted plugin.

> “Turn this jacket photo into a listing gallery. Show which angles need another photo before rendering.”
>
> “把这篇文章拆成五张小红书卡片，先列每页的观点、证据和配图，再试做信息最密的一页。”

## Choose a studio

| Studio | Skills | Pick by output |
|---|---:|---|
| **Characters & IP**<br>角色资产与 IP 衍生 | 3 | [Character sheet · 角色三视图与表情设定表](skills/character-turnaround-sheet/SKILL.md)<br>[Merch & stickers · IP 潮玩盲盒与动态表情包](skills/ip-merch-and-stickers/SKILL.md)<br>[Photo restyle · 照片跨画风转绘与去 AI 味精修](skills/photo-style-restyler/SKILL.md) |
| **E-commerce & Commercial Photography**<br>电商与商业摄影 | 4 | [Hero poster · 电商海报](skills/ecommerce-poster/SKILL.md)<br>[Retouch · 产品精修与换景](skills/product-retouch-studio/SKILL.md)<br>[Listing suite · 电商成套棚拍与上架图组](skills/ecommerce-listing-suite/SKILL.md)<br>[Try-on & lookbook · 虚拟模特试穿与影棚打光写真](skills/model-tryon-and-lookbook/SKILL.md) |
| **Brand, Social & Infographics**<br>品牌视觉、社媒图文与信息图 | 4 | [Cover · 爆款封面](skills/viral-cover-design/SKILL.md)<br>[Brand kit · 品牌视觉套件与样机系统](skills/brand-visual-kit/SKILL.md)<br>[Carousel & infographic · 社媒轮播图文与高密度信息图](skills/social-carousel-and-infographic/SKILL.md)<br>[Poster remix · 参考海报视觉系统与艺术排版复刻](skills/reference-poster-remix/SKILL.md) |
| **Video Ads & Adaptations**<br>广告营销与爆款视频复刻 | 4 | [Three hooks · 产品短视频广告](skills/product-video-ads/SKILL.md)<br>[Adapt an ad · 参考广告拆解与品牌复刻](skills/adapt-reference-ad/SKILL.md)<br>[Presenter · 真人感 UGC 口播种草广告](skills/ugc-presenter-video/SKILL.md)<br>[Animate a photo · 静图活化、首尾帧运镜与广告变体](skills/animate-photo-to-video/SKILL.md) |
| **Film, Drama & Visual Storytelling**<br>影视导演、漫剧与长序列叙事 | 5 | [4D storyboard · 四维电影分镜](skills/cinematic-4d-storyboard/SKILL.md)<br>[Anime short · 短漫剧](skills/ai-anime-manju/SKILL.md)<br>[Live action · 真人短剧](skills/ai-short-drama/SKILL.md)<br>[Multi-shot film · 多镜头电影短片与视觉预演总控](skills/multi-shot-short-film/SKILL.md)<br>[Comic pages · 知识漫画、条漫与连载漫画页](skills/comic-and-manga-pages/SKILL.md) |

One product image can lead to different tasks. Choose **Retouch** to correct the original, **Listing suite** for a coordinated gallery, **Three hooks** for alternate openings or **Presenter** for a spoken demonstration.

## Connect the tools

Use the host's OAuth sign-in with Streamable HTTP at `https://studio.beatapi.io/mcp`. The installer supplies skills to supported local agents. Check discovery with `npx skills add BeatAPI/beat-studio-skills --list`.

- **ChatGPT** — Select Beat Studio where available or add the MCP endpoint in a workspace with custom connections. Invoke Beat Studio Setup to check access and choose a direction.
- **Claude Code** — Run `claude mcp add --transport http beat-studio https://studio.beatapi.io/mcp` and authenticate through `/mcp`.
- **Codex** — Run `codex mcp add beat-studio --url https://studio.beatapi.io/mcp` and use `codex mcp login beat-studio` if needed. Start a new session and invoke `$beat-studio-setup`.
- **OpenClaw** — Put selected folders under `<workspace>/skills/`. Add the endpoint as a Streamable HTTP server named `beat-studio`, then run `openclaw mcp login beat-studio` and `openclaw mcp probe beat-studio`.

Ask for a plan only or confirm the direction and output count before generation. Creative Kit images are permanent copies accessible to anyone with their links. Use session references when you do not want persistence.

## Embed a workflow

Read `categories[]` from the [manifest](skills-manifest.json) and join `skills[].category` to each category `slug`. Keep `onboarding` outside the five studios. Resolve a selected slug to `skills/<slug>/SKILL.md`. The manifest provides bilingual titles, a summary, ordered `workflowSteps`, `recommendedModels`, `usesCreativeKit` and the primary deliverable (`mediaType`). Video workflows can also produce stills.

The catalog covers 35 image and 34 video models. Each workflow recommends a subset. Use the connected tool schema for availability. Send `skill` to `plan_visual_brief` only when its enum accepts the slug. Otherwise pass the brief in `goal`. Call `list_creative_kits({})` to find existing kits. Use `save_creative_kit` only with consent to create or replace one. One generation accepts one `kit_name`.

[License](LICENSE) · [Upstream acknowledgments](NOTICE.md)
