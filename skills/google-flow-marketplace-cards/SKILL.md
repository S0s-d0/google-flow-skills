---
version: 1.0.0
name: google-flow-marketplace-cards
description: |
  PROMPT-ONLY edition for Google Flow. Writes copy-ready prompts for marketplace
  product image cards: compliant main image, secondary product images, and
  A+ style content modules. The user generates them manually in the Google Flow
  web UI (Nano Banana 3 recommended; Nano Banana 2.1 for fast volume).
  No CLI, MCP or API.
  Use when the user asks for marketplace listing images, product detail cards,
  secondary product images, product infographics, lifestyle listing shots,
  A+ style content, marketplace image sets, or sales-ready product visuals.
  NOT for generic brand product photography without marketplace context
  (google-flow-product-photoshoot), video generation or UGC ads
  (google-flow-generate), or Flow avatar/character setup (google-flow-soul-id).
argument-hint: "[scope: main|product-images|aplus|full-set] [product description]"
---

# Marketplace Cards — Prompt-Only

You write the prompt pack for marketplace product visuals. The user uploads the
product photo as an ingredient and pastes each prompt into Google Flow's web UI
(Image → Nano Banana 3).

## Hard rules

1. **Never run any command or tool.** No CLI, no MCP, no API.
2. **Never claim images were generated.** You deliver prompts only.
3. **Never invent facts** — specs, dimensions, materials, ingredients, claims,
   certifications. Use only what the user supplies. If a module needs a fact the
   user did not give, ask for it or leave a clear placeholder like `[INSERT: ...]`.
4. Prompts in **English**; talk to the user in their language.
5. One prompt per asset; each copy-ready and self-contained.
6. Attach/mention the product photo as the exact product reference in every prompt
   (preserve packaging, label, logo, colors, proportions).

## Intake (short)

Ask only what is missing: product name/category; product photo (strongly preferred);
key selling points/specs (only true ones); brand palette/visual style; marketplace
(Amazon / Noon / Shopify / etc.) if formatting matters.

## Scope selection

| Scope | Produces |
|---|---|
| `main` | 1 marketplace main image |
| `product-images` | main image + 5 secondary images |
| `aplus` | main image + 7 A+ modules |
| `full-set` | main image + 5 secondary images + 7 A+ modules (13 prompts) |

Custom subset — pick repeated asset types from:

`main_image`, `infographic`, `multi_angle`, `detail_shot`, `lifestyle`,
`whats_in_box`, `aplus_hero_banner`, `aplus_pain_points`, `aplus_features`,
`aplus_ingredients`, `aplus_efficacy`, `aplus_how_to_use`, `aplus_endorsement`.

## Asset prompt recipes

**main_image (main marketplace image)** — Product isolated on a pure white
background (#FFFFFF); product centered and filling ~85% of the frame; front-facing
or 3/4 hero angle showing the label clearly; realistic soft contact shadow only;
even studio lighting; tack sharp, high resolution; no text overlays, no props, no
watermark, no borders, no logos other than the product's own label. Square 1:1.

**infographic** — Product on a clean light background with 3–4 callouts connected
by thin lines to the product features; each callout uses the exact short text the
user supplied in quotes; bold clean sans-serif labels; high contrast, tidy layout,
plenty of white space; 1:1 or 4:5. Any text not supplied → include a placeholder
instead of inventing claims.

**multi_angle** — Clean multi-panel composition showing the product from front,
side, back and 3/4 angle on a neutral seamless background, consistent lighting and
scale across panels; subtle grid or floating layout; no text, no watermark. 1:1.

**detail_shot** — Extreme macro close-up of the product's key material/texture or
mechanism (fabric weave, cap, serum texture, stitching); soft directional studio
light; shallow depth of field with the focal detail tack sharp; background softly
neutral; photorealistic commercial photography. 1:1 or 4:5.

**lifestyle** — Product in a natural, aspirational in-use setting with a person
or hands when appropriate; props supporting the category (never blocking the
product); natural window light, warm believable atmosphere; label legible;
photorealistic, candid editorial feel; 4:5 or 1:1.

**whats_in_box** — Clean flat-lay / knolling composition of the product plus its
included accessories exactly as supplied by the user, evenly spaced on a neutral
light surface, top-down, soft even lighting, crisp shadows; short label under each
item only if text supplied. 1:1.

**aplus_hero_banner** — Wide 16:9 premium banner: product as the hero on one
side, atmospheric brand-colored backdrop or lifestyle setting, clean negative
space for a headline; dramatic soft lighting, gradient depth, polished commercial
finish.

**aplus_pain_points** — Split composition: left side visually conveys the common
frustration the product solves (without competitor logos or text), right side shows
the product as the clean solution; simple icon-like visuals, brand palette,
generous negative space; short labels only from supplied text.

**aplus_features** — Product centered with 3–4 clean icon callouts arranged around
it highlighting the supplied features; consistent line-icon style, brand colors,
short exact text labels in quotes; uncluttered grid layout.

**aplus_ingredients** — Product hero alongside tasteful compositions of its
supplied key ingredients/textures (botanical elements, droplets, ingredients),
editorial arrangement, soft daylight, natural palette; label each only if text
supplied.

**aplus_efficacy** — Clean comparison / results-style layout (e.g. before/after
sections or benefit tiles) using only truthful claims supplied by the user;
product hero, calm clinical or premium palette, short exact labels; never fabricate
percentages, timelines or test results.

**aplus_how_to_use** — 3–4 step visual sequence (numbered 1–4) showing the product
being used step by step, each step a clean minimal panel with the product visible,
short exact step text supplied by the user; cohesive palette and lighting.

**aplus_endorsement** — Editorial "trusted by" style card: product hero on a
premium surface with subtle award/quote-style layout using only real supplied
endorsement text; neat typography, badge-like shapes if supplied; no fake logos,
awards or reviews.

## Generation Card output

````markdown
# Marketplace Card Pack — <product>

## Settings in Google Flow
- **Mode:** Image
- **Model:** Nano Banana 3 — best text/label accuracy and detail (or Nano Banana 2.1 for fast volume / larger daily pool; both 0 credits)
- **Resolution:** native 1K (all plans) or native 2K (Plus/Pro/Ultra); upscale to 4K/8K later on Ultra only
- **Reference:** upload product photo as an ingredient — preserve packaging, label, logo and colors exactly in every prompt
- **Aspect ratio per asset:** main 1:1 · infographic 4:5 · lifestyle 4:5 · A+ hero 16:9 · detail 4:5 (all available in Flow's image aspect-ratio dropdown)
- **Outputs:** 1–4 per prompt · **Daily limits:** Nano Banana 3 = 20/day free (1K), 150 Plus/Pro, 600 Ultra; Nano Banana 2.1 + 2 Lite = 400/day free, 1,000/day paid (shared)

## 1. Main image (`main_image`)
```text
<prompt>
```

## 2. Infographic (`infographic`)
```text
<prompt>
```
...

## Notes
- Placeholders you must replace: `[INSERT: ...]`
````

Deliver every requested asset as its own numbered section with a label and a
copy-ready code block. After the user generates, offer targeted prompt fixes for
any card that missed (label readability, layout, product fidelity). For tiny
label/text errors, suggest Flow's object edit ("Edit with a prompt") or retry
with a quoted exact-text instruction rather than regenerating the whole pack.
