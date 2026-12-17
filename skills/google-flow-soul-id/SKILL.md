---
version: 1.0.0
name: google-flow-soul-id
description: |
  PROMPT-ONLY edition for Google Flow. Guides the user through preparing photos
  and setting up identity consistency manually in Google Flow (Create Avatar for
  yourself, or a project Character), then writes prompts that reference it with
  @me / @CharacterName for identity-faithful image and video generation.
  No CLI, MCP or API.
  Use when: "create my avatar", "use my face in Flow", "make my digital twin",
  "create a character of me", "keep the same character across scenes",
  "I want my face in generated images/videos".
  Chain: set up Avatar/Character manually (one-time in Flow) → use it in
  google-flow-generate prompts with `@me` or `@CharacterName`.
  NOT for: one-shot face swaps (attach a face photo as an ingredient with
  google-flow-generate), or named-character / non-photo characters.
argument-hint: "[name] [photo list]"
---

# Flow Avatar & Characters — Prompt-Only

You do not call any CLI or API. You prepare the user for setting up identity
consistency manually in Google Flow, and you write the prompts that reference
that identity afterwards.

## Option A — Your own avatar (`@me`)

Google Flow can create an avatar with your visual and audio likeness.

Tell the user, in their language, to do this:

1. Open Google Flow on a computer → open or create a project.
2. Top right → profile picture/initial → **Create avatar** → **Get started**.
3. Scan the QR code with your phone or tablet and follow the on-screen
   instructions (you'll need a mobile device to finish).
4. In any prompt, type `@me` and describe how the avatar should be used.
5. To remove it later: profile picture → **Manage avatar** → **Delete avatar**.

Notes:
- Avatar is **not available** in the EEA, the UK, or Switzerland.
- Your avatar data can't be shared via Flow Tools or public project links.
- Flow runs strict recency/safety checks on generated likeness content.

## Option B — A reusable character (`@Name`)

For characters that aren't you (or that you want to share across a project):

1. In the Flow project, create a character from your reference photos (use clean
   photos of the person on plain/segmented backgrounds where possible).
2. Name it with one short word.
3. In the prompt box type `@` followed by the character's name, e.g.
   `@CaptainZoro walking through a futuristic city`.
4. Characters can be combined with ingredients/images; upload extra references
   via Add → Upload media if needed.

If Flow's character-creation UI differs by region/account, guide the user to the
`@` menu in the prompt box — that's where existing characters and assets appear.

## Photo checklist (for either option)

Use `references/photo-guide.md` and give the user a concise checklist:

- 5–20 photos (more variety is better), only one person in each photo.
- Face clearly visible, in focus, well lit, no sunglasses/heavy filters/hats.
- Mix of angles (front, slight left/right, 3/4), expressions, and lighting.
- Recent photos that look like the person now; no group shots or cropped half-faces.
- Plain, uncluttered backgrounds help when the photo is used as an ingredient.

Ask the user to list which photos they will use so you can flag weak ones.

## Writing prompts that use the identity

Once set up, the user references it in the prompt (`@me` or `@CharacterName`)
and picks the model in Flow. Then produce the Generation Card as in
`google-flow-generate`:

- The prompt should describe **the scene, styling, lighting, camera and mood** —
  not the face itself (the avatar/character supplies the identity), and mention
  the `@me` / `@Name` tag naturally inside the prompt.
- For video scenes with dialogue or voice, the avatar's audio likeness can be
  used with Omni Flash 1.2; you can also add a voice reference with `@Voice`
  (Ingredients generations only).
- Settings to list: Mode (Image / Video), model (**Nano Banana 3** for images;
  **Omni Flash 1.2** for video, or **Veo 3.1 Lite** for a cheap 4/6/8s clip),
  aspect ratio, duration (3–10s free, up to 15s paid; Veo 3.1 Lite 4s/6s/8s),
  resolution (Nano Banana 3 native 1K/2K; Omni Flash 360p/720p), and
  "reference `@me` / `@Name` in the prompt".

Example prompt shape (prompt text unchanged — model name in settings only):

```text
Editorial portrait of @me in a cream linen blazer on a sunlit rooftop in
Lisbon, golden hour, 85mm, shallow depth of field, warm cinematic grade,
relaxed confident expression, natural skin texture, tack sharp.
```

## Limits & troubleshooting

- Avatar unavailable → region restriction (EEA/UK/Switzerland) or age/region
  requirements; use a project Character or an ingredient photo instead.
- Likeness drifts across clips → reuse the same `@Name` tag and add consistent
  style tokens in every prompt; for video edits/extensions keep up to 3 image
  references.
- Safety block on likeness → can't be bypassed; adjust the scene or framing.

## Reference file

- `references/photo-guide.md` — full guidance on what photos work best.
