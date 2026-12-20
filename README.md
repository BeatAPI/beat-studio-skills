# Beat Studio Skills

[BeatAPI](https://beatapi.io) · [Beat Studio MCP](https://studio.beatapi.io/mcp) · [Skill manifest](skills-manifest.json) · [MIT](LICENSE)

Turn a scene into a timed storyboard, a character sheet into a short drama, or one product photo into three video openings. Eight independent Agent Skills work in English and Chinese with Beat Studio's 35 image and 34 video models.

```sh
npx skills add BeatAPI/beat-studio-skills
```

**Try a storyboard first** · “Plan an eight-second shot at a rainy station. Reveal a second face in the glass at six seconds. Show the board before rendering.”

**中文直接说** · “用这张台灯照片设计三条竖屏短片。只改前 3 秒，先给我看分镜。”

## Choose a skill

| Skill | Start with | Get |
|---|---|---|
| [Beat Studio Setup · 快速上手](skills/beat-studio-setup/SKILL.md) | A new connection | Access check and six starting points |
| [Cinematic 4D · 四维分镜](skills/cinematic-4d-storyboard/SKILL.md) | One reveal or a script | Timed camera moves, sound cues and first-frame direction |
| [Anime & Manju · 短漫剧](skills/ai-anime-manju/SKILL.md) | Character idea or drawing | Three-view sheet and animated beats |
| [Live-Action Drama · 真人短剧](skills/ai-short-drama/SKILL.md) | Dialogue | Matched performances and shot/reverse shot |
| [Hero Poster · 电商海报](skills/ecommerce-poster/SKILL.md) | A product benefit | Store and social layouts with room for type |
| [Video & Social Cover · 爆款封面](skills/viral-cover-design/SKILL.md) | A title and payoff | A legible thumbnail in the destination crop |
| [Product Retouch · 产品精修](skills/product-retouch-studio/SKILL.md) | An original photo | Material-specific lighting and scene edits |
| [Product & UGC Ads · 产品短视频](skills/product-video-ads/SKILL.md) | One product photo | Three opening hooks and one shared demo plan |

## Connect your host

The install command adds instructions to supported agents. Rendering also requires the Beat Studio tools. Use Streamable HTTP at `https://studio.beatapi.io/mcp` and sign in through the host's OAuth flow.

- **ChatGPT** — Connect Beat Studio where available, or add the MCP URL in a workspace that supports [custom connections](https://developers.openai.com/codex/mcp/). Select the app in chat. If the plugin does not bundle these skills yet, attach the chosen `SKILL.md` as instructions. Local CLI installation does not update ChatGPT.
- **[Claude Code](https://code.claude.com/docs/en/mcp)** — Run `claude mcp add --transport http beat-studio https://studio.beatapi.io/mcp` and use `/mcp` to authenticate. In Claude hosts with custom connectors, add the same URL and supply the chosen skill.
- **[Codex](https://developers.openai.com/codex/mcp/)** — Run `codex mcp add beat-studio --url https://studio.beatapi.io/mcp`, then `codex mcp login beat-studio` if prompted. Start a new session and invoke `$beat-studio-setup`.
- **[OpenClaw](https://docs.openclaw.ai/tools/mcp)** — Place selected skill directories under [`<workspace>/skills/`](https://docs.openclaw.ai/agent). In Settings → MCP add a Streamable HTTP server named `beat-studio`. Run `openclaw mcp login beat-studio` and verify with `openclaw mcp probe beat-studio`.

Ask for **Beat Studio Setup** to check the connection. A skill runs when the host invokes it. You can request a written plan only. Before rendering, confirm the direction and number of outputs. Track each job by task ID. Saved Creative Kit images are permanent copies accessible to anyone with their links.

## Integrate

Read `skills-manifest.json` → `skills[]`. Resolve each `slug` to `skills/<slug>/SKILL.md` and load the matching instructions on demand. Each entry gives a title, summary, recommended model IDs and selection guidance. Check the live tool schemas for available models and parameters. [BeatAPI OpenAPI](https://beatapi.io/openapi.json) covers a broader catalog.

[License](LICENSE) · [Upstream acknowledgments](NOTICE.md)
