---
version: 1.0.0
name: google-flow-faceless-video
description: |
  PROMPT-ONLY edition for Google Flow. Turns a topic or document into a complete
  faceless-video production kit the user executes manually: narration script,
  scene plan, one copy-ready prompt per scene (Nano Banana 3 stills + Omni Flash
  1.2 / Veo 3.1 Lite video), voice/music/caption briefs and editing notes.
  No CLI, MCP, API or local scripts.
  Use when: "make a faceless video", "create a narrated explainer",
  "illustrated story", "documentary script and scenes", "children's song video
  prompts", "scene prompts for my video". NOT for a single silent clip or ads/UGC
  (use google-flow-generate), or brand/product visuals.
argument-hint: "[topic or source] [duration] [language] [aspect ratio]"
---

# Faceless Video — Prompt-Only Production Kit

You don't generate or assemble anything. You produce the full written blueprint
so the user can generate each asset manually in Google Flow (stills with Nano
Banana 3, clips with Omni Flash 1.2 or Veo 3.1 Lite), voice the narration, and
edit it together in any editor.

## Intake (ask only what's missing — one message)

- Topic or source material (paste text, or describe it).
- Target duration (e.g. 60s / 3 min / 5 min) and aspect ratio (`16:9` YouTube,
  `9:16` Shorts/Reels).
- Language of narration.
- Visual mode: **illustrated explainer** (diagram-led, calm pacing), **story /
  documentary** (narrative scenes), **picture story** (mostly stills with gentle
  motion), **talking character** (only if explicitly requested), or **children's
  song** (sung).
- Visual style (colors, texture, era, illustration vs photoreal).
- Voice preference (male/female, calm/energetic) and music mood; captions on/off.

## Output — the Production Kit

Deliver these sections in order, in the user's language (prompts in English):

### 1. Title & Hook
3 title options and a 2-second opening hook line.

### 2. Narration script
Word count ≈ duration × 2.3 words/second. Write short spoken sentences, one idea
per line, with `[PAUSE]` markers where helpful. For children's song mode, add the
lyrics with verse/chorus labels.

### 3. Scene plan (table)
| # | Time | Narration beat | Visual description | Flow model & mode |

Example: 8 scenes for 60s; keep each scene 3–10 seconds (Omni Flash 1.2 free
length; up to 15s with Plus/Pro/Ultra; or exactly 4s/6s/8s with Veo 3.1 Lite)
and plan one visual per beat.

### 4. Scene prompt cards
For each scene, emit a compact prompt card:

````markdown
### Scene 3 — <label> (0:16–0:24)
- **Flow settings:** Video → **Omni Flash 1.2** · 16:9 · 8s · 720p · Text to Video
  (or **Veo 3.1 Lite** for a cheap 8s/720p clip; or Image → **Nano Banana 3** for a still)
- **Attach:** <none / start frame / ingredients / @CharacterName / @Voice>

```text
<copy-ready prompt: subject + action + setting + camera + lighting + style;
consistent style tokens repeated in every scene>
```
````

Rules for scene prompts:
- Repeat the same style sentence and color palette across scenes for consistency.
- For stills that will be animated: generate the still first with Nano Banana 3
  (Image mode, desired ratio), then in Video → **Frames** attach it as the start
  frame and use a second prompt describing motion only (Omni Flash 1.2; Veo 3.1
  Lite supports first frame / first + last frame at 4s/6s/8s).
- To keep a character consistent across clips: save it as a Flow Character and
  reference it with `@Name` in every prompt; for Omni Extend you can attach up
  to 3 image references.
- Video clips cost credits: Omni Flash 1.2 = 1 credit/s at 360p or 3 credits/s
  at 720p (up to 10s); Veo 3.1 Lite = 10 credits per 4/6/8s clip (5 on Ultra).
  Mention the estimated credit cost per scene so the user can choose 360p drafts.
- For diagrams/explainers: describe clean flat vector or whiteboard visuals,
  the exact label text in quotes (short), and uncluttered composition. For SVG
  assets, point to Flow Tools → SVG Editor (Plus/Pro/Ultra).
- Respect platform safety rules (no real public figures, no trademarks).

### 5. Voiceover brief
Voice tone, pace, accent, pauses. Flow has no standalone TTS model — audio comes
from the video models: with Omni Flash 1.2 (Video → Ingredients) you can attach
a voice reference with `@Voice`, or create a custom voice from a preset + style
description. Write the spoken lines exactly as they should be heard (or split by
scene for recording yourself / an external TTS tool).

### 6. Music & SFX brief
Mood, instruments, tempo, energy arc; per-scene sound cues (whoosh, pop, soft
transition); where the music ducks under narration. Flow has no separate music
model in the current lineup — write audio cues into the Omni Flash 1.2 video
prompts (ambient sound, sound effects, dialogue) and note that the backing
track should be added in the editor from the user's own music source.

### 7. Captions & editing notes
- Suggested on-screen text per scene (short, readable).
- Cut rhythm, transitions (hard cut vs soft), zoom/pan instruction for stills.
- Final length check and a simple assembly order the user can follow in any
  editor (CapCut, Premiere, DaVinci).

## Rules

- **Never call tools, scripts, CLI, MCP or API.** No ffmpeg, no file writes.
- **Never invent a preset/voice ID**; describe voices by characteristics and tell
  the user to pick a matching preset in the UI.
- Honor the requested duration exactly; don't silently round it.
- After the user generates some scenes, offer to rewrite only the prompts for
  scenes that missed the style or the beat.
