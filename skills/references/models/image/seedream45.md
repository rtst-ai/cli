# Seedream 4.5 — `seedream45`

**Provider:** ByteDance (Seed) · **Underlying model:** Seedream 4.5 ·
**Modality:** text-to-image and image editing (unified architecture) ·

Seedream 4.5 is an incremental upgrade over `seedream40`: a dramatically
improved text-rendering system (multi-line layouts, more font styles, special
characters), better color accuracy / dynamic range, fewer artifacts, and
tighter prompt adherence and style control. Reach for it when typography and
color fidelity matter — posters, infographics, branded layouts. For the newest
ByteDance models (transparent backgrounds, layer decomposition, but max 2K) use
`seedream55`, `seedream50-pro` or `seedream50-flash`; for the baseline use
`seedream40`.

## rtst usage

```bash
rtst image create seedream45 --prompt "..." [--image <file>] [--aspect-ratio 16:9] [--resolution 2K|4K] [--samples N] --wait --json
```

## Parameters (enforced by the rtst API)

- **Aspect ratios (`--aspect-ratio`):** `1:1`, `3:4`, `4:3`, `16:9`, `9:16`, `2:3`, `3:2`, `21:9`. Always pass one: a request with neither `--aspect-ratio` nor `--resolution` comes back as a 9:16 portrait.
- **Resolutions (`--resolution`):** `2K`, `4K` (upper case; no 1K tier).
- **Samples (`--samples`):** 1 to 15 variations per call.
- **Input images (`--image <file-or-url>`):** 0 to 14, repeatable; local files auto-upload.
  Blend multiple references into a new composition, or edit a single image.
- `--grid 2x2|3x3`: render a single grid image instead of one picture (only valid with `--samples 1`; other pairings are ignored by the API).
- **Prompt:** required, up to 6000 characters.
- **Cost:** at the time of writing a flat price per image at both resolutions; preview with `--estimate`.
- Live parameter list: `rtst model get seedream45 --json`.

## How to prompt it

Use the five-part structure the 4.5 guide recommends, **front-loading the most
important concept** (4.5 weights earlier tokens more heavily):

> **subject → style → composition → lighting/atmosphere → technical params.**

- **Length:** aim for ~30–100 words. 4.5 can get confused by overly long prompts.
- **Lighting** is a strong lever: `golden hour`, `dramatic side lighting`,
  `soft diffused light`, `low-key`, `high-key`.
- **Technical tags:** `85mm lens`, `shallow depth of field`, `4K detail`.
- **Text:** quote the literal string, specify font characteristics, and keep it
  concise — 4.5 handles serif/sans-serif/script/display fonts and multi-line
  layouts with correct spelling.
- **Editing (with `--image`):** same Action + Object + Attributes pattern as 4.0
  (`replace the background…`, `change "OPEN" to "CLOSED", keep the font`).
- **Troubleshooting:** for wrong style use explicit negations (`not cartoon-like`)
  and reinforce the target aesthetic; for messy composition, state spatial
  relationships and use photography terms (`medium shot`).

## Example prompts

```bash
# 1. Typography-heavy infographic (text-to-image)
rtst image create seedream45 --prompt "Clean fitness infographic, three vertical panels, bold multi-line headline \"TRAIN SMART\" with sans-serif subtitles, flat pastel palette, soft even lighting, crisp vector look, high resolution" --aspect-ratio 1:1 --resolution 2K --samples 3 --wait --json

# 2. Photoreal portrait, front-loaded subject
rtst image create seedream45 --prompt "Female CEO with short blonde hair, confident expression, navy suit; corporate headshot style, neutral office background, studio lighting, shallow depth of field, 85mm, high-end" --wait --json

# 3. Instruction edit preserving text and color
rtst image create seedream45 --prompt "Change the sky to a dramatic sunset with warm side lighting, keep the storefront and the sign text \"BAKERY\" unchanged" --image ./shop.jpg --wait --json
```

## Limitations & tips

- **Cited (wavespeed/fal 4.5 guides):** improved text rendering, better color/
  dynamic range, tighter prompt adherence; earlier-token weighting; ~30–100 word
  sweet spot. In rtst it renders at 2K or 4K.
- **Inferred / unverified:** BytePlus's official "4.0–4.5" doc page did not
  return prompt-guide content at fetch time, so the prompting advice here leans on
  community guides. The rtst limits above (8 ratios, 2K/4K, up to 14 references,
  up to 15 samples) come from the live catalog: `rtst model get seedream45 --json`.
- As with 4.0, dense body text and very small fonts still degrade; keep rendered
  copy to headlines and short labels.
