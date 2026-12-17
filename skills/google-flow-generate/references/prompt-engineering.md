# Prompt Engineering

## Basics

Google Flow models reward concrete, sensory prompts.

- **Subject + setting + style**: "a red fox curled in a snowy pine forest, golden hour, cinematic"
- **Camera**: lens (35mm, 85mm), angle (low, overhead), motion (dolly in, tracking shot)
- **Lighting**: rim light, neon glow, moody backlight
- **Style/medium**: oil painting, watercolor, photograph, anime, 3D render

Keep it under ~200 words. Models distort with very long prompts.

## Text in images

Wrap exact words in double quotes and describe style briefly: `a bold sans-serif
headline reading "LAUNCH DAY", top-left, high contrast`. Keep on-image text to a
few words, not paragraphs.

## Image-to-image and edits

When the user attaches a reference image, the prompt should describe what changes,
not redescribe the input.

Bad: "a man with brown hair in a leather jacket holding coffee, made into anime"
Good: "transform into anime style, vibrant colors, soft cel shading; keep the pose and outfit unchanged"

## Image-to-video

A start frame anchors the first frame. The prompt describes motion only:

- Verbs: zooms in, dollies left, sweeping pan, slow push, fast whip
- Subject motion: "the dancer spins", "smoke rises slowly"
- Don't redescribe the static frame — the model already has it.

## Negative phrasing

Most models don't expose a negative-prompt field. Phrase positively:

- Instead of "no blur" → "tack sharp"
- Instead of "no people" → "uninhabited landscape"

## Aspect ratio guidance (Google Flow)

- Video: `16:9` — landscape, cinematic; `9:16` — vertical, social
- Images: `1:1`, `16:9`, `9:16`, `4:3`, `3:4`, `4:5`, `5:4`, `3:2`, `2:3`,
  `21:9`, `4:1`, `1:4`, `8:1`, `1:8` (see `model-catalog.md`)

## Safety

Flow rejects or blocks prompts that violate its policies. Avoid:

- Real public figures
- Sexual content
- Trademarks / branded characters
