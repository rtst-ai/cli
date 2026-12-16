# Seedream 5.0 Pro (`seedream50-pro`)

**Provider:** ByteDance (via BytePlus ModelArk) · **Underlying model:** Dola Seedream 5.0 Pro (`dola-seedream-5-0-pro`) ·
**Modality:** text-to-image / image editing / layer decomposition

The high-precision 5.0 model: precise control over where elements go and what they look like, text-to-image and editing with up to 10 reference images at 1K to 2K, plus layer decomposition (one image split into a base image and up to 16 transparent layers). Reach for it for layout-critical compositions, multi-reference edits where placement matters, and layer splits where quality matters more than price. `seedream50-flash` has the same controls at a flat low price; `seedream55` adds text-to-transparency, up to 99 layers and text OCR.

## rtst usage

```bash
# Generate or edit
rtst image create seedream50-pro --prompt "..." [--image <file-or-url> ...] [--aspect-ratio 16:9] [--resolution 1k|1.5k|2k] [--samples N] --wait --json

# Split one image into layers (--samples = number of layers you are quoted for)
rtst image create seedream50-pro --prompt "..." --image <file> --param layer_decomposition=true --samples 6 --wait --json
rtst image download <id>
```

Preview the price for free with `--estimate` on the same command, or `rtst image cost seedream50-pro --resolution 2k --images 3`.

## Parameters (enforced by the rtst API)

- **Aspect ratios (`--aspect-ratio`):** `1:1`, `3:4`, `4:3`, `16:9`, `9:16`, `2:3`, `3:2`, `21:9`. If you omit it and pass an `--image`, the ratio is taken from the first image's shape (nearest of these).
- **Resolutions (`--resolution`):** `1k`, `1.5k`, `2k` (lower case). **Pass `--resolution 2k` to get 2K:** without `--resolution` the image is generated at about 1024x1024 and priced at the low tier.
- **Samples (`--samples`):** 1 to 4 images (each is a separate generation). In layer mode `--samples` is the layer count instead.
- **Reference images (`--image`):** 0 to 10, repeatable, local files auto-upload.
- **Background (`--param background=opaque|transparent`):** `opaque` is the default. `transparent` needs **exactly one `--image` that is itself a transparent PNG** (with an alpha channel); there is no text-to-transparency on 5.0 (use `seedream55` for that). Transparent output is PNG.
- **Prompt:** required, up to 6000 characters.
- **Layer decomposition:**
  - `--param layer_decomposition=true` with **exactly one** `--image`.
  - The **prompt decides how many layers come back**; `--samples` sets the number you are quoted and charged for, **2 to 16** (1 is raised to 2, more than 16 is clamped to 16). Name the elements you want and set `--samples` to match.
  - `--param size=1K|1.5K|2K|auto` sets the tier of the base image and layers (default `auto`, which follows the input image).
  - `--param optimize_prompt=fast` is accepted in layer mode only (the default is `standard`).
  - Output is 1 base image plus N transparent PNG layers. In the job JSON the first image is the base. `rtst image download <id>` saves them all.
- **Cost (at the time of writing):** 1k and 1.5k = 6 credits per image, 2k = 12. The first reference image is free and each extra one adds a fraction of a credit (one image with 3 references = 7). Layer jobs: 4 credits per layer plus the base image (4, or 6 above about 2.6 MP; `auto` is quoted at 6), so 8 layers = 38, or 36 with `--param size=1K`. Always check with `--estimate`.
- Live, authoritative parameter list and rules: `rtst model get seedream50-pro --json`.

## How to prompt it

- **Be spatially explicit.** This model's strength is placement: say where each element goes ("the logo top-left, the bottle centered on the lower third, the headline across the top in a bold sans-serif").
- **Structure:** subject, attributes, setting, composition, lighting, style. Front-load the most important concept. Natural sentences over tag lists.
- **Edits:** action + object + attributes ("replace the background with a marble countertop", "move the cup to the right edge", "keep the label text unchanged").
- **Multi-reference:** name each image's role and order your `--image` flags to match: "Image 1 is the product, Image 2 the model, Image 3 the background; place the product in the model's left hand".
- **Text:** put exact copy in double quotes with font style, color and position. Keep text to headlines and short labels.
- **Layers:** list the elements to separate ("background, sofa, lamp, rug, the wall art, the headline text") and set `--samples` to that count.

## Example prompts

```bash
# 1. Layout-precise poster at 2K
rtst image create seedream50-pro --prompt "A minimalist concert poster. Top third: the headline \"NIGHT SHIFT\" in a tall condensed sans-serif, white. Center: a single saxophone lit by a cyan spotlight against deep navy. Bottom: \"LIVE 21.03\" small and centered. Strong negative space, grainy print texture." --aspect-ratio 2:3 --resolution 2k --wait --json

# 2. Multi-reference product placement
rtst image create seedream50-pro --prompt "Image 1 is the watch, Image 2 the model, Image 3 the location. Put the watch on the model's left wrist, the model leaning on the railing from Image 3 at golden hour. Keep the watch face and strap design exactly as in Image 1." --image ./watch.png --image ./model.jpg --image ./terrace.jpg --aspect-ratio 4:3 --resolution 2k --wait --json

# 3. Split an interior photo into 6 layers at 1K, then download them
rtst image create seedream50-pro --prompt "Separate into layers: background walls and floor, the sofa, the floor lamp, the rug, the plant, the wall art" --image ./living-room.jpg --param layer_decomposition=true --samples 6 --param size=1K --wait --json
rtst image download <id>
```

## Limitations & tips

- **Max 2K,** and 2K costs double the 1k/1.5k price. Draft at 1k or 1.5k, then re-run the winner at 2k. For 4K use `seedream45` or `seedream40`.
- **Transparency is image-to-transparency only:** exactly one reference, which must already have an alpha channel. For a transparent result from a text prompt use `seedream55`.
- **Layer count is decided by the prompt,** not enforced by `--samples` (unlike `seedream55`, where the count is a hard cap). Name the elements clearly.
- **Same request surface, lower price:** `seedream50-flash` takes exactly the same flags at a flat 3 credits per image with free references. Try Flash first for volume work and switch to Pro when precision falls short.
- BytePlus content moderation applies; blocked prompts come back as failed jobs.
