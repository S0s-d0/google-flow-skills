# Google Flow Models — Reference (December 2026)

Verified against Google Flow Help (models & supported features, credits, create
videos/images pages) as of mid-December 2026.

## Video models (2 active)

Retired on December 5, 2026: Veo 3.1 Fast, Veo 3.1 Quality, Omni Flash 1.1.
Do not recommend them.

### Gemini Omni Flash 1.2 — main video model

- **Use for:** higher visual quality and consistency, longer lengths,
  duration-based pricing; text to video, frames to video, ingredients/references
  to video, video-to-video editing, Omni Extend, upscaling.
- **Who:** all users can access; free accounts get 3–10s; Plus/Pro/Ultra
  subscribers get 3–15s and Extend/upscale features.
- **Aspect ratios:** both orientations (16:9 and 9:16).
- **Lengths:** 3–10s (all users); 11–15s (subscribers only).
- **Resolution:** 360p or 720p generation; upscale 360p → 720p/1080p (paid;
  4K upscale Ultra only). 360p costs one-third of 720p.
- **Inputs:** text, frames (start/end), ingredients (images/video), voice
  references (`@Voice`, ingredients generations only), uploaded video for edits.
- **Video-to-video editing:** upload up to 60s / 1GB (.mov, .mp4, .avi, .wmv);
  trim to 30s; select a segment up to 10s (15s for subscribers); prompt the
  change; up to 3 conversational refinement turns. Edit modes like insert,
  remove and camera can't be applied to extended clips.
- **Omni Extend:** subscribers only; extend by 3–10s; up to 3 image references
  to keep character/environment consistency.
- **Custom voices:** pick a preset voice, then describe how to style it.
- **Credits:**

| Feature | Resolution | Cost |
|---|---|---|
| Generate/edit up to 10s (all users) | 360p | 1 credit/s |
| | 720p | 3 credits/s |
| 11–15s (subscribers) | 360p | 1/s up to 10s, then 2/extra s |
| | 720p | 3/s up to 10s, then 6/extra s |
| Extend 3–10s (subscribers) | 360p | 1 credit/s added |
| | 720p | 3 credits/s added |
| Upscale to 720p/1080p (subscribers) | up to 1080p | 0 credits for 1–10s, then 1/s |
| Upscale to 4K (Ultra only) | 4K | 50 credits flat for 1–10s, then 5/s |

### Veo 3.1 Lite — low-cost 720p baseline

- **Use for:** dependable, low-cost standard 720p creation.
- **Aspect ratios:** both orientations.
- **Lengths:** exactly 4s, 6s, or 8s.
- **Resolution:** 720p.
- **Supported:** text to video, frames to video (first frame; first + last
  frame), ingredients/references to video (**8s videos only**).
- **Not supported:** video-to-video editing, extend videos.
- **Credits:** 10 credits per 4s/6s/8s clip (5 credits on Google AI Ultra).
  "Lower Priority" mode costs 0 credits but is limited to Ultra 20x
  subscribers and family plan managers.

## Image models (4 listed; 0 credits — daily limits instead)

### Nano Banana 3 — default, best quality (added December 8, 2026)

- Next-generation model for exceptional quality, photorealism and rapid
  generation.
- Native 1K/2K generation; up to 14 reference images; curated styles.
- Object-level editing, layers, transparent backgrounds; extract object as
  transparent PNG; remove background; recolor; remove object.
- Flow Tools on Nano Banana 3: **Image Extract** (up to 6 transparent PNG
  layers) and **SVG Editor** (editable vector output) — Plus/Pro/Ultra only.
- Upscales: 2K (most plans), 4K (Ultra), 8K from native 2K (Ultra, web only).

### Nano Banana 2.1 — standard fast model

- Fast, high-quality everyday image generation and editing.
- Shares one combined daily image pool with Nano Banana 2 Lite.

### Nano Banana 2 Lite — efficient fast model

- Highly efficient model for fast, high-quality generation and editing.
- Shares one combined daily pool with Nano Banana 2.1.

### Nano Banana Pro — retired December 22, 2026

- Advanced model for complex designs and accurate details; was Ultra-only.
- **Do not recommend** — replaced by Nano Banana 3.

### Image aspect ratios in Flow

1:1, 16:9, 9:16, 4:3, 3:4, 4:5, 5:4, 3:2, 2:3, 21:9, 4:1, 1:4, 8:1, 1:8.

### Daily image limits (resets 24h after first generation on that model)

| Model / feature | No plan | Plus & Pro | Ultra |
|---|---|---|---|
| Nano Banana 3 — native 1K | 20/day | 150/day | 600/day |
| Nano Banana 3 — native 2K | — | 75/day | 300/day |
| Nano Banana 2.1 + 2 Lite (shared) | 400/day | 1,000/day | 1,000/day |
| 2K upscale (all models) | 200/day | 500/day | 500/day |
| 4K upscale | — | — | 200/day |
| 8K upscale (Nano Banana 3 from native 2K) | — | — | 50/day |
| Image Extract (NB3 tool) | — | 30/day | 120/day |
| SVG Editor (NB3 tool) | — | 15/day | 60/day |

Failed or safety-blocked generations don't count toward limits.

## Credits overview (December 2026)

- Every account gets **50 Google Flow credits per day** (resets on first
  generation; unused don't roll over).
- Plus: +200/month · Pro: +1,000/month · Ultra $100: +10,000/month ·
  Ultra $200: +25,000/month.
- Images and image upscales cost **0 credits**.
- Non-subscribers may be blocked from video generation during peak hours
  (~2–5 PM UTC); images and Flow Agent still work.
- Always check the prompt-box **Settings** panel for live credit costs — limits
  can change.

## Flow features for prompt-only guidance

- **Flow Agent:** toggle in prompt box; routes to the best model; can create
  multiple variations; "Confirm before generating" = Always/Never.
- **Frames (Video → Frames):** start frame and/or end frame → prompt the action
  or transition between them.
- **Ingredients (Video → Ingredients):** attach images/videos; characters via
  `@CharacterName` or `@me` (avatar); voices via `@Voice` (only in ingredient
  generations); custom voices built from a preset + style description.
- **Characters & Avatar:** create an avatar from profile picture → Create avatar
  (QR flow on phone; not available in EEA/UK/Switzerland); characters live in
  projects and are referenced with `@Name`.
- **Style presets:** Add → Style or type `@` + style name.
- **Video editing:** edit clips with text prompts (see Omni Flash 1.2 above).
- **Video upscaling:** Omni Flash 360p → 720p/1080p (subscribers; 1 credit/s
  over 10s) or 4K (Ultra only; 50 credits flat for 1–10s).
- **Scenebuilder:** assemble sequences in Flow.
- **Flow Tools (left sidebar → Templates):** Image Extract, SVG Editor, and
  other specialized Nano Banana 3 templates (Plus/Pro/Ultra).

## Not in Flow

- Standalone audio / music / SFX / TTS models.
- 3D asset (GLB / mesh) generation.
- Virality Predictor / video scoring.
- 4K native video generation (only upscaling).
- Imagen models (removed from Flow).
