# GPT 2.5 (`gpt25sunburst`, `gpt25flare`)

**Provider:** OpenAI · **Underlying model:** GPT Image 2.5 (`gpt-image-2.5-sunburst`, `gpt-image-2.5-flare`) ·
**Modality:** text-to-image / image editing

OpenAI's GPT Image 2.5 pair, the successor to `gpt20`: strong photorealism, reliable instruction-following edits, accurate text, and identity preservation, with up to 16 reference images and five quality tiers (`low` to `max`). Two names, same parameters:

- **`gpt25sunburst`**: tighter control over complex layouts. Pick it for dense posters, infographics, UI mocks, and multi-element compositions.
- **`gpt25flare`**: built for fast everyday generations. Pick it for quick drafts, simple edits and volume.

Choose `gpt26sunburst` / `gpt26flare` when you need animated GIF or SVG output, or the `complexity` control; choose `gpt20` only to match older `gpt20` results.

## rtst usage

```bash
rtst image create gpt25sunburst --prompt "..." [--image <file-or-url> ...] --aspect-ratio 1:1 [--resolution 1K|2K|4K] [--quality low|medium|high|xhigh|max] [--samples N] --wait --json
rtst image create gpt25flare    --prompt "..." --aspect-ratio 16:9 --wait --json
```

Preview the price for free by adding `--estimate`, or `rtst image cost gpt25sunburst --quality high --resolution 2K`.

## Parameters (enforced by the rtst API)

Identical for both models:

- **Aspect ratios (`--aspect-ratio`):** `1:1`, `4:3`, `3:4`, `3:2`, `2:3`, `16:9`, `9:16`, `21:9`. **Always pass one:** a request without it can come back as a 1024x1536 portrait.
- **Resolutions (`--resolution`):** `1K` (default), `2K`, `4K`. 1K uses the standard sizes (1024x1024, 1536x1024, 1792x1024 ...); 2K and 4K target a long edge of about 2048 and 3840 px, kept within the API's limits for each ratio.
- **Quality (`--quality`):** `low` (default), `medium`, `high`, `xhigh`, `max`. Higher tiers spend more effort on detail and text and take longer. Measured against `gpt20`, 2.5 `high` is about the effort of `gpt20 medium`, and 2.5 `max` about `gpt20 high`.
- **Samples (`--samples`):** 1 to 10.
- **Reference images (`--image`):** 0 to 16, repeatable, local files auto-upload. Used for editing, references and multi-image compositing.
- **Prompt:** required, up to 5000 characters.
- **Cost:** at the time of writing both models quote a flat 6 credits per image. Price may come to vary with quality and resolution, so check every new combination with `--estimate`.
- Live, authoritative parameter list: `rtst model get gpt25sunburst --json` (or `gpt25flare`).

## How to prompt it

Prompt it like a design spec: explicit, structured, and with the intended use stated.

- **Order:** background/scene, subject, key details, text, constraints/exclusions. For complex briefs use short labeled lines (`Scene:`, `Subject:`, `Text:`, `Constraints:`).
- **Text rendering:** put exact copy in double quotes, say font style, size, color and placement, and spell unusual brand names letter by letter. For text-heavy work use `--quality high` or above.
- **Edits:** "change only X, keep everything else the same", and restate what must be preserved (face, logo, product shape) on every iteration.
- **Multi-image:** refer to inputs by order and role ("apply the style of Image 2 to Image 1", "put the product from Image 1 into the scene of Image 3"). Order your `--image` flags to match.
- **Photorealism:** use photography language (lens, aperture feel, light direction); avoid "concept art" or "cinematic" wording when you want a real photo. Describe UI mockups as if they are shipping products.
- **Sunburst vs Flare:** give Sunburst the long, layout-heavy prompts; keep Flare prompts direct and single-purpose.

## Example prompts

```bash
# 1. Layout-heavy infographic on Sunburst, high quality
rtst image create gpt25sunburst --prompt "Scene: clean white background. Subject: a 4-step vertical infographic titled \"FROM BEAN TO CUP\" in bold black sans-serif at the top. Steps, top to bottom, each with a simple line icon and a one-line caption: \"1. Harvest\", \"2. Roast\", \"3. Grind\", \"4. Brew\". Constraints: generous spacing, warm brown accent color, no extra text, no watermark." --aspect-ratio 2:3 --resolution 2K --quality high --wait --json

# 2. Identity-preserving edit with a reference on Sunburst
rtst image create gpt25sunburst --prompt "Edit Image 1: dress the person in the navy blazer from Image 2 and place them in a bright modern office with floor-to-ceiling windows. Preserve the face, hairstyle and expression exactly. Match natural daylight and shadows." --image ./headshot.jpg --image ./blazer.jpg --aspect-ratio 3:4 --quality medium --wait --json

# 3. Fast everyday drafts on Flare
rtst image create gpt25flare --prompt "A cozy reading nook by a rainy window, warm lamp light, a cat asleep on a knitted blanket, photorealistic, shallow depth of field" --aspect-ratio 16:9 --samples 4 --wait --json
```

## Limitations & tips

- **Default quality is `low`.** Fine for drafts; for customer-facing images or dense text, pass `--quality high` (or `xhigh`/`max` for the hardest cases).
- **No `--output-format`** is listed for 2.5; outputs are standard raster images. For GIF or SVG use `gpt26sunburst` / `gpt26flare`.
- Even with strong text rendering, long paragraphs can slip. Keep copy short and iterate.
- OpenAI content policy applies (real-person likeness limits, restricted content); refusals come back as failed jobs.
