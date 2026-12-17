# CLAUDE.md — Google Flow Skills (Prompt-Only)

## What this is

Prompt-only skills for **Google Flow** (`flow.google.com`) — image and video
prompt engineering, branded product photography, marketplace cards, YouTube
thumbnails, identity consistency (Flow Avatar & Characters), and faceless-video
production kits.

The agent **never runs a CLI, MCP server, or API**. It emits a copy-ready
**Generation Card** (prompt + settings + inputs + optional variants); the user
pastes it into the Google Flow web UI and generates manually.

Lineup covered (December 2026): Gemini Omni Flash 1.2 and Veo 3.1 Lite for
video; Nano Banana 3, Nano Banana 2.1, Nano Banana 2 Lite for images.

```
google-flow-soul-id             →  sets up identity in Flow (Avatar @me / Character @Name)
google-flow-generate            →  writes prompts for all Flow image/video models & modes
google-flow-product-photoshoot  →  self-contained, brand visuals via Nano Banana 3
google-flow-marketplace-cards   →  marketplace main, secondary, and A+ style images
google-flow-youtube-thumbnail   →  thumbnail concepts, prompts, surgical tweak prompts
google-flow-faceless-video      →  narrated faceless-video production kit
```

## Repository structure

```
google-flow-skills/
├── README.md                                   # overview + Flow model lineup table
├── CLAUDE.md                                   # this file
├── VERSION  LICENSE  .gitignore
├── gemini-extension.json  GEMINI.md            # Gemini CLI extension
├── .claude-plugin/{marketplace.json,plugin.json}
├── .codex-plugin/plugin.json
├── .cursor-plugin/plugin.json
├── .github/workflows/validate-skills.yml       # CI: frontmatter, version sync, refs, orphans
└── skills/
    ├── google-flow-generate/
    │   ├── SKILL.md
    │   └── references/
    │       ├── model-catalog.md
    │       └── prompt-engineering.md
    ├── google-flow-soul-id/
    │   ├── SKILL.md
    │   └── references/
    │       └── photo-guide.md
    ├── google-flow-product-photoshoot/
    │   └── SKILL.md
    ├── google-flow-marketplace-cards/
    │   └── SKILL.md
    ├── google-flow-youtube-thumbnail/
    │   ├── SKILL.md
    │   └── references/
    │       ├── thumbnail-frameworks.md
    │       └── text-overlay-bake.md
    └── google-flow-faceless-video/
        └── SKILL.md
```

## Prompt-only conventions

All skills follow the same contract: the agent writes the prompt, the user
generates in Google Flow. There is no binary, no auth, and no network call.

- **Never call tools/CLI/MCP/API or claim anything was generated.** The
  deliverable is text: prompt + settings.
- **Prompts in English**; explanations and questions in the user's language.
  Settings stay in English.
- **Generation Card** (`skills/google-flow-generate/SKILL.md`): Prompt → Settings to
  pick in Google Flow → Inputs to attach (in order) → Variants → Notes.
- **Settings must exist in Flow:** Mode (Image / Video → Text to Video / Frames
  / Ingredients / Video edit), Model, Aspect ratio, Duration (video only),
  Resolution/quality, Outputs (1–4), Extras (`@CharacterName`, `@me`, `@Voice`,
  frames, ingredients, style, Agent on/off).
- **Source of truth for models:** `skills/google-flow-generate/references/model-catalog.md`.
  Never invent model names; pick only from the Flow lineup. Mention retired
  models only to say "do not use".
- **Source of truth for prompt craft:** `skills/google-flow-generate/references/prompt-engineering.md`
  (under ~200 words, concrete and sensory, positive phrasing, safety rules).
- **Modes in Flow:** Text to Video, Frames to Video, Ingredients/References to
  Video, Video-to-video editing (Omni Flash 1.2), Omni Extend (subscribers), and
  Image generation/editing (Nano Banana 3 / 2.1 / 2 Lite).
- **Credits & limits:** images cost 0 credits (daily per-model limits instead);
  video costs credits (Omni Flash 1.2: 1 credit/s at 360p, 3 credits/s at 720p,
  3–10s free / 3–15s paid; Veo 3.1 Lite: 10 credits per 4/6/8s clip, 5 on Ultra).
  Always point the user to Flow's prompt-box Settings panel for live costs.
- **Not in Flow:** standalone audio/music/TTS models (audio comes from the video
  models), 3D asset generation, Virality Predictor, 4K native video. Say so
  instead of inventing a model.

## Model knowledge

When Google Flow changes its lineup, update the generate skill knowledge instead
of relying on memory.

For models:
- Update `skills/google-flow-generate/references/model-catalog.md` with the model's
  purpose, supported modes, aspect ratios, lengths, resolution, and credit cost.
- Update `skills/google-flow-generate/SKILL.md` only when model routing/defaults change.
- Update `README.md`'s lineup table to match.

For features (Agent, Frames, Ingredients, Extend, upscaling, Flow Tools, etc.):
- Describe how to use them in the prompt-only flow (what to click/attach and
  what the prompt should say); never promise output from the skill itself.
- Remove guidance for retired features/models rather than keeping stale notes.

## The 300-line rule

Each `SKILL.md` should aim for under 300 lines. Skill files are loaded into the agent's context whenever the skill triggers — every line costs latency and tokens.

**The test:** if removing a section from `SKILL.md` would NOT break the agent's ability to decide what to do next, it belongs in `references/`. If it WOULD break decision-making, it stays.

**What stays in SKILL.md:**

- Frontmatter (`name`, `description`, `argument-hint`).
- Stage flow overview — what stages exist, when to enter each.
- Decision trees — model selection, mode selection, target detection.
- UX rules that apply on every turn.
- Short pointers: `See references/X.md for details`.

**What moves to references/:**

- Full model catalogs, settings tables and credit/limit tables.
- Asset classification tables and routing matrices.
- Prompt galleries and style preset libraries.
- Error handling patterns and troubleshooting trees.
- Anything an agent only needs once, after deciding the path.

## Self-contained skills

Each skill folder is **independent**. No `../` parent-directory references. Every file in `references/` is reachable from that skill's `SKILL.md`, so each skill can be copied standalone into an agent's skills directory.

If two skills happen to share a doc (e.g. both `google-flow-generate` and `google-flow-soul-id` need a photo checklist), keep separate copies. Drift between skills is acceptable as long as each skill is internally consistent.

## Version sync

A single repo-wide version must match every skill and plugin manifest:

- `VERSION` — the source of truth.
- `skills/google-flow-generate/SKILL.md` — `version:` in frontmatter.
- `skills/google-flow-soul-id/SKILL.md` — `version:` in frontmatter.
- `skills/google-flow-product-photoshoot/SKILL.md` — `version:` in frontmatter.
- `skills/google-flow-marketplace-cards/SKILL.md` — `version:` in frontmatter.
- `skills/google-flow-youtube-thumbnail/SKILL.md` — `version:` in frontmatter.
- `skills/google-flow-faceless-video/SKILL.md` — `version:` in frontmatter.
- `.claude-plugin/marketplace.json` — `plugins[0].version`.
- `.claude-plugin/plugin.json` — top-level `version`.
- `.codex-plugin/plugin.json` — top-level `version`.
- `.cursor-plugin/plugin.json` — top-level `version`.
- `gemini-extension.json` — top-level `version`.

Current version: `1.0.0`. CI (`.github/workflows/validate-skills.yml`) fails if
any drift. Bump everything together when the Flow lineup or a skill's behavior
changes, and note the change in `README.md`.

## Skill chaining

Skills communicate through the prompt box, not implicit state.

- `google-flow-soul-id` sets up the user's avatar (`@me`) or a project Character (`@Name`) in Flow and teaches the photo checklist.
- `google-flow-generate` consumes that identity by referencing `@me` / `@CharacterName` naturally in the prompt (plus `@Voice` for voice references in Ingredients generations).
- `google-flow-product-photoshoot` does not chain — it owns its own prompt modes.
- `google-flow-marketplace-cards` does not chain by default — prompts stay self-contained.
- `google-flow-youtube-thumbnail` is self-contained; it can call `google-flow-generate` for a generic clip only when the user asks for the video itself.
- `google-flow-faceless-video` owns narrated long-form kits (script, scene plan, per-scene prompts, voice/music/caption briefs). Generic short video generation stays in `google-flow-generate`.

When the user asks for both identity AND output in one request ("set up my avatar from these photos AND make a video of me"), run `google-flow-soul-id` first, then `google-flow-generate`. Don't batch-ask questions across skills — finish the setup guidance, then write the prompt card.

## Adding a new skill

TL;DR: new `skills/google-flow-<name>/SKILL.md` folder, follow the existing frontmatter convention (`version`, `name`, `description` with `Use when` triggers, `Chain` rules, `NOT for` boundaries, `argument-hint`), keep it prompt-only (no CLI/MCP/API), list it in `.claude-plugin/marketplace.json`, update `README.md` and `GEMINI.md`.

## Eval discipline (when running evals)

When data exists, fix it in place:

> **Key Decisions (Do Not Revisit Without Data)**
>
> [Empty for now. Each entry should be a defended choice — "X over Y because: Z% on metric M across N runs." Adding here means the next contributor cannot revert without showing other numbers.]

Until then, treat any major default (model selection, mode selection, prompt enhancer behavior) as conventional rather than empirical.

## Related projects

- [Google Flow](https://flow.google.com/) — where the user generates manually.
- Google Flow Help — models & supported features, credits, create videos/images, avatars.
- [Agent Skills spec](https://agentskills.io/specification.md) — frontmatter format and validation.
