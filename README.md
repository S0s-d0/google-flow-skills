# Google Flow Prompt-Only Skills

Prompt-only skills for **Google Flow** (`flow.google.com`), updated for the
December 2026 model lineup. The agent **writes the prompt, the settings and the
reference-upload order**, and **you** generate manually in the Google Flow web
UI. Nothing here calls a CLI, an MCP server or any API.

Adapted from [`higgsfield-ai/skills`](https://github.com/higgsfield-ai/skills)
(MIT): the prompts are unchanged; only model names, modes, settings, limits and
feature guidance were re-targeted to Google Flow.

## Flow lineup used in these skills (December 2026)

| Type | Model in Flow | Notes |
|---|---|---|
| Video | **Gemini Omni Flash 1.2** (`Omni Flash`) | Main video model: text to video, frames, ingredients, video-to-video edit, Omni Extend, voices. 360p/720p; 3–10s free, 3–15s with Plus/Pro/Ultra. 1 credit/s at 360p, 3 credits/s at 720p. |
| Video | **Veo 3.1 Lite** | Low-cost 720p baseline: 4s/6s/8s; text, first frame, first+last frame, ingredients (8s only); no edit/extend. 10 credits per clip (5 on Ultra). |
| Image | **Nano Banana 3** | Default/best: photorealism, up to 14 references, native 1K/2K, object-level editing, layers, transparent background, Flow Tools (Image Extract, SVG Editor). |
| Image | **Nano Banana 2.1** | Standard fast generation/editing; shares daily pool with 2 Lite. |
| Image | **Nano Banana 2 Lite** | Efficient fast generation/editing. |
| Image | ~~Nano Banana Pro~~ | Ultra-only and retired December 22, 2026 — not recommended. |

Retired December 5, 2026 (not used): Veo 3.1 Fast, Veo 3.1 Quality, Omni Flash 1.1.

Other Flow facts baked into the skills:
- Images cost 0 credits; daily limits instead (free: 20 Nano Banana 3 at 1K +
  400 combined for 2.1/2 Lite).
- 50 Flow credits/day for everyone; paid plans add monthly credits.
- Video ratios: 16:9 and 9:16. Image ratios: 1:1, 16:9, 9:16, 4:3, 3:4, 4:5,
  5:4, 3:2, 2:3, 21:9, plus extreme ratios.
- Features: Flow Agent, Frames, Ingredients, `@CharacterName`, `@me` avatar,
  `@Voice` / custom voices, video-to-video edit, Omni Extend, upscaling,
  Scenebuilder, style presets, object editing, Flow Tools.
- Not in Flow: standalone audio/music/TTS models (audio comes from video
  models), 3D asset generation, Virality Predictor, 4K native video.

## Included skills

| Skill | What it gives you |
|---|---|
| `google-flow-generate` | Copy-ready image / video prompts, Flow model routing, Generation Card output |
| `google-flow-product-photoshoot` | Brand-quality product photo prompts across 10 modes (studio, lifestyle, hero banner, try-on, restyle…) |
| `google-flow-marketplace-cards` | Marketplace main image, secondary images and A+ content prompts |
| `google-flow-youtube-thumbnail` | Truthful high-CTR thumbnail concepts, prompts, 3D-logo prompt and surgical tweak prompts |
| `google-flow-soul-id` | Photo checklist for Flow Avatar (`@me`) / project Character (`@Name`) setup, then prompts that use it |
| `google-flow-faceless-video` | Full production kit: script, scene plan, one prompt per scene, voice/music/caption briefs |

## Repository layout

```
google-flow-skills/
├── README.md
├── CLAUDE.md                          # maintainer guide for agents
├── LICENSE  VERSION  .gitignore
├── gemini-extension.json  GEMINI.md   # Gemini CLI extension
├── .claude-plugin/                    # Claude Code plugin + marketplace
├── .codex-plugin/plugin.json          # Codex plugin
├── .cursor-plugin/plugin.json         # Cursor plugin
├── .github/workflows/validate-skills.yml
└── skills/
    ├── google-flow-generate/          # SKILL.md + references/{model-catalog,prompt-engineering}.md
    ├── google-flow-product-photoshoot/
    ├── google-flow-marketplace-cards/
    ├── google-flow-youtube-thumbnail/# SKILL.md + references/{thumbnail-frameworks,text-overlay-bake}.md
    ├── google-flow-soul-id/           # SKILL.md + references/photo-guide.md
    └── google-flow-faceless-video/
```

## Install with `npx skills`

Works with any agent supported by the [`skills`](https://skills.sh) CLI
(Claude Code, Codex, Cursor, Gemini CLI, OpenCode, GitHub Copilot, Windsurf,
Amp, Roo, Kilo, Trae, Antigravity, …).

```bash
# list available skills in this repo
npx skills add S0s-d0/google-flow-skills --list

# install all six into your current project
npx skills add S0s-d0/google-flow-skills --skill '*'

# install globally
npx skills add S0s-d0/google-flow-skills --skill '*' -g

# install for specific agents only
npx skills add S0s-d0/google-flow-skills --skill '*' -g -a claude-code -a codex -a opencode -a cursor -a gemini-cli

# non-interactive
npx skills add S0s-d0/google-flow-skills --skill '*' -g -y
```

No publish step is needed: the GitHub repo **is** the package, and skills.sh
indexes repos from anonymous install telemetry.

## Install as a plugin / extension

- **Claude Code** → `.claude-plugin/plugin.json` + `.claude-plugin/marketplace.json`:
  ```
  /plugin marketplace add S0s-d0/google-flow-skills
  /plugin install google-flow-skills@google-flow-skills
  ```
- **Codex** → `.codex-plugin/plugin.json` (`skills: "./skills"`). Install via
  `npx skills add S0s-d0/google-flow-skills -a codex` or Codex's plugin UI.
- **Cursor** → `.cursor-plugin/plugin.json`. Install via
  `npx skills add S0s-d0/google-flow-skills -a cursor`.
- **Gemini CLI** → `gemini-extension.json` + `GEMINI.md`; skills live in `skills/`:
  ```bash
  gemini extensions install https://github.com/S0s-d0/google-flow-skills
  ```
- **OpenCode / Windsurf / Copilot / others** → `npx skills add … -a <agent>`
  copies/symlinks each skill into that agent's skills directory.

You can also copy any `skills/<name>/` folder manually into your agent's skills
directory (e.g. `~/.agents/skills/<name>/` or `~/.claude/skills/<name>/`). Keep
each folder self-contained (`SKILL.md` + its `references/`).

## Example prompts

- "Make me a photorealistic image of a fox in a snowy forest, 16:9"
- "product lifestyle shot of my coffee bottle on a kitchen counter"
- "YouTube thumbnail concept for a video about X"
- "Turn this document into a one-minute faceless explainer in Arabic, 9:16"

The agent replies with a prompt block to paste into Google Flow, the settings to
pick, and which reference images to attach in what order. Paste the result back
if you want it refined.

## Updating

```bash
npx skills update            # update installed skills
npx skills check             # check for updates / local changes
```

## License

MIT — see [LICENSE](./LICENSE). Original work © 2026 Higgsfield AI; prompt-only
Google Flow modifications © 2026 Mohammed Mansour.
