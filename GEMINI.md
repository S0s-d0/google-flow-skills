# Google Flow Prompt-Only Skills

This extension bundles six prompt-only skills under `skills/`. Each skill writes
copy-ready prompts for Google Flow models; the user generates manually in the
Google Flow web UI (`flow.google.com`). Nothing here calls a CLI, an MCP server
or any API.

Lineup covered (December 2026): Gemini Omni Flash 1.2 and Veo 3.1 Lite for video;
Nano Banana 3, Nano Banana 2.1 and Nano Banana 2 Lite for images.

| Skill | Use for |
|---|---|
| `google-flow-generate` | Images and video prompts; Flow model routing; Generation Card output |
| `google-flow-product-photoshoot` | Brand/product photography prompts (10 modes) |
| `google-flow-marketplace-cards` | Marketplace main/secondary/A+ image prompts |
| `google-flow-youtube-thumbnail` | High-CTR thumbnail concepts, prompts and tweak prompts |
| `google-flow-soul-id` | Photo checklist + Flow Avatar (`@me`) / Characters (`@Name`) setup and prompts |
| `google-flow-faceless-video` | Full faceless-video production kit (script, scenes, prompts) |

When the user asks for a visual, load the matching `skills/<name>/SKILL.md` and
follow its output contract (a copy-ready prompt block + Flow settings + inputs to
attach). Reference files live in `skills/<name>/references/`.
