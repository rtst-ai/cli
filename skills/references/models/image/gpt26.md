# GPT 2.6 (`gpt26sunburst`, `gpt26flare`)

**Provider:** OpenAI · **Underlying model:** GPT Image 2.6 (`gpt-image-2.6-sunburst`, `gpt-image-2.6-flare`) ·
**Modality:** text-to-image / image editing / animated GIF / vector SVG

OpenAI's GPT Image 2.6 pair. Everything GPT 2.5 does (photorealism, accurate text, identity-preserving edits, up to 16 references, five quality tiers), plus three additions: **animated GIF output**, **vector SVG output**, and a **`complexity`** control for how much the model plans before rendering. Two names, same parameters:

- **`gpt26sunburst`**: the full model. Pick it for complex layouts, dense text, and SVG/GIF work where quality matters.
- **`gpt26flare`**: the faster sibling. Pick it for quick drafts and volume.

If you need neither GIF/SVG nor `complexity`, `gpt25sunburst` / `gpt25flare` take the same other flags and are pinned to a fixed model snapshot, so their output is more stable over time.

## rtst usage

```bash
rtst image create gpt26sunburst --prompt "..." [--image <file-or-url> ...] --aspect-ratio 1:1 [--resolution 1K|2K|4K] [--quality low|medium|high|xhigh|max] [--output-format png|jpeg|webp|gif|svg] [--param complexity=low|medium|high] [--samples N] --wait --json
rtst image download <id>      # saves png/jpeg/webp, and also .gif and .svg outputs
```

Preview the price for free by adding `--estimate`, or `rtst image cost gpt26sunburst --quality high --output-format gif`.

## Parameters (enforced by the rtst API)

Identical for both models:

- **Aspect ratios (`--aspect-ratio`):** `1:1`, `4:3`, `3:4`, `3:2`, `2:3`, `16:9`, `9:16`, `21:9`. **Always pass one:** a request without it can come back as a 1024x1536 portrait.
- **Resolutions (`--resolution`):** `1K` (default), `2K`, `4K`. 2K and 4K target a long edge of about 2048 and 3840 px.
- **Quality (`--quality`):** `low` (default), `medium`, `high`, `xhigh`, `max`.
- **Output format (`--output-format`):** `png` (default), `jpeg`, `webp`, and, **for subscribers only**, `gif` and `svg`. Without a subscription, `gif`/`svg` requests are refused.
  - **`gif`**: an animated GIF of 9 frames. `1K` only; up to **3 samples at 1:1** and **2 samples at other ratios**. Each frame is about half the still size (512x512 at 1:1).
  - **`svg`**: vector output, **one image per request** (`--samples 1`).
- **Complexity (`--param complexity=low|medium|high`):** how much the model plans before rendering. The API default is `high`; `low` is faster for simple images. It does not change the price.
- **Samples (`--samples`):** 1 to 10 (lower for GIF/SVG, see above).
- **Reference images (`--image`):** 0 to 16, repeatable, local files auto-upload.
- **Prompt:** required, up to 5000 characters.
- **Cost:** at the time of writing both models quote a flat 6 credits per image. Price may come to vary with quality, resolution and output format, so check every new combination with `--estimate`. The estimate does not enforce every rule (it will quote `svg` with `--samples 2`), so a quote does not prove a combination is allowed.
- Live, authoritative parameter list and rules: `rtst model get gpt26sunburst --json` (`params`, `param_rules`).

## How to prompt it

Same spec-style prompting as GPT 2.5: background/scene, subject, key details, exact text, constraints. State the intended use.

- **Text:** exact copy in double quotes with font style, size, color and placement; use `--quality high` or above for text-heavy work.
- **Edits:** "change only X, keep everything else", and restate what to preserve on every iteration. Refer to multiple inputs by order and role.
- **`complexity`:** leave it at the default (`high`) for multi-element layouts and infographics; use `--param complexity=low` for simple single-subject images where speed matters.
- **GIF:** describe one short, looping motion and keep the scene simple ("a cup of coffee with steam rising and curling, looping"). Name the start and end state so the loop reads clearly. Small, bold subjects survive the reduced frame size best.
- **SVG:** ask for flat, vector-friendly artwork: clean shapes, a limited palette, no photographic textures or soft gradients ("flat vector logo of a fox head, three colors, geometric shapes, no text"). Icons, logos, badges and simple illustrations work best.

## Example prompts

```bash
# 1. Hero poster with exact text on Sunburst at 2K, high quality
rtst image create gpt26sunburst --prompt "Scene: a rainy city street at night, neon reflections on wet asphalt. Subject: a small ramen shop front, warm light spilling out. Text: a neon sign reading \"OPEN LATE\" above the door, rendered verbatim in pink neon script. Constraints: photorealistic, no other text, no watermark." --aspect-ratio 2:3 --resolution 2K --quality high --wait --json

# 2. Animated GIF (subscribers): 1K only, up to 3 samples at 1:1
rtst image create gpt26sunburst --prompt "A cute cartoon cat on a windowsill slowly blinking and flicking its tail, looping animation, flat pastel colors, simple background" --output-format gif --aspect-ratio 1:1 --resolution 1K --samples 2 --wait --json
rtst image download <id>

# 3. Vector SVG logo on Flare (subscribers): one per request, low complexity
rtst image create gpt26flare --prompt "Flat vector logo of a stylized mountain inside a circle, two colors (deep teal and white), clean geometric shapes, no text, centered" --output-format svg --aspect-ratio 1:1 --param complexity=low --wait --json
rtst image download <id>
```

## Limitations & tips

- **GIF and SVG are subscriber-only.** Without a subscription use `png`, `jpeg` or `webp`.
- **GIF limits:** 1K only, 9 frames, at most 3 samples (1:1) or 2 (other ratios). **SVG:** one image per request.
- **Default quality is `low`.** Pass `--quality high` (or `xhigh`/`max`) for customer-facing or text-heavy work.
- **Flare vs Sunburst:** Flare is faster; if a Flare result misses layout or text detail, re-run the same flags on Sunburst.
- 2.6 is not pinned to a dated model snapshot, so results for the same prompt can shift over time. Use `gpt25*` when you need stable, repeatable output.
- OpenAI content policy applies; refusals come back as failed jobs.
