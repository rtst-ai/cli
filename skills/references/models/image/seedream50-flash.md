# Seedream 5.0 Flash (`seedream50-flash`)

**Provider:** ByteDance (via BytePlus ModelArk) · **Underlying model:** Dola Seedream 5.0 Flash (`dola-seedream-5-0-flash`) ·
**Modality:** text-to-image / image editing / layer decomposition

The fast, cost-efficient 5.0 model: the same request surface as `seedream50-pro` (1K to 2K, up to 10 reference images, transparent backgrounds from a transparent reference, layer decomposition up to 16 layers) at a **flat 3 credits per image at every resolution, with free reference images**. Reach for it for high-volume production, interactive iteration, many-reference edits, and cheap layer splits. Step up to `seedream50-pro` when placement precision matters, or to `seedream55` for text-to-transparency, more layers, or text OCR.

## rtst usage

```bash
# Generate or edit
rtst image create seedream50-flash --prompt "..." [--image <file-or-url> ...] [--aspect-ratio 16:9] [--resolution 1k|1.5k|2k] [--samples N] --wait --json

# Split one image into layers (--samples = number of layers you are quoted for)
rtst image create seedream50-flash --prompt "..." --image <file> --param layer_decomposition=true --samples 8 --wait --json
rtst image download <id>
```

Preview the price for free with `--estimate` on the same command, or `rtst image cost seedream50-flash --samples 4`.

## Parameters (enforced by the rtst API)

- **Aspect ratios (`--aspect-ratio`):** `1:1`, `3:4`, `4:3`, `16:9`, `9:16`, `2:3`, `3:2`, `21:9`. If you omit it and pass an `--image`, the ratio is taken from the first image's shape (nearest of these).
- **Resolutions (`--resolution`):** `1k`, `1.5k`, `2k` (lower case). **Pass `--resolution 2k` to get 2K:** without `--resolution` the image is generated at about 1024x1024. Price is the same at every tier, so there is no reason not to ask for `2k`.
- **Samples (`--samples`):** 1 to 4 images (each is a separate generation). In layer mode `--samples` is the layer count instead.
- **Reference images (`--image`):** 0 to 10, repeatable, local files auto-upload. Free.
- **Output format (`--output-format`):** `png` or `jpeg`.
- **Background (`--param background=opaque|transparent`):** `opaque` is the default. `transparent` needs **exactly one `--image` that is itself a transparent PNG** (with an alpha channel), and the output is PNG. No text-to-transparency on 5.0 (use `seedream55`).
- **Prompt:** required, up to 6000 characters.
- **Layer decomposition:**
  - `--param layer_decomposition=true` with **exactly one** `--image`.
  - The **prompt decides how many layers come back**; `--samples` sets the number you are quoted and charged for, **2 to 16** (1 is raised to 2, more than 16 is clamped). Name the elements you want and set `--samples` to match.
  - `--param size=1K|1.5K|2K|auto` sets the tier of the base image and layers (default `auto`, which follows the input image).
  - Output is 1 base image plus N transparent PNG layers. In the job JSON the first image is the base. `rtst image download <id>` saves them all.
- **Cost (at the time of writing):** flat 3 credits per output image at every resolution; references are free (`--samples 4` = 12). A layer job is (1 + layers) x 3, so 8 layers = 27 and the 16-layer maximum = 51. Always check with `--estimate`.
- Live, authoritative parameter list and rules: `rtst model get seedream50-flash --json`.

## How to prompt it

Prompt it like the other Seedream models; it rewards clear, concrete direction more than long prose.

- **Structure:** subject, attributes, setting, composition, lighting, style. Front-load the main concept.
- **Edits:** action + object + attributes ("replace the background with a beach at sunset", "recolor the hoodie forest green", "keep the face and logo unchanged").
- **Multi-reference:** name each image's role ("Image 1 is the character, Image 2 the outfit, Image 3 the background") and order your `--image` flags to match. References cost nothing here, so give it all the context it needs.
- **Text:** exact copy in double quotes, with font style, color and position; keep it short.
- **Iterate cheaply:** run `--samples 4` and pick, rather than polishing a single prompt for a long time.
- **Layers:** list the elements to separate and set `--samples` to that count.

## Example prompts

```bash
# 1. Four quick product-shot variations at 2K (same price as 1k)
rtst image create seedream50-flash --prompt "Studio product photo of a matte white ceramic coffee mug on a light oak table, soft window light from the left, gentle shadow, minimal Scandinavian styling, commercial photography" --aspect-ratio 4:3 --resolution 2k --samples 4 --wait --json

# 2. Character + outfit + scene from three free references
rtst image create seedream50-flash --prompt "Image 1 is the character, Image 2 the jacket, Image 3 the street. Dress the character in the jacket and place them walking down the street at dusk, neon reflections on wet pavement, keep the character's face and hairstyle unchanged" --image ./character.png --image ./jacket.png --image ./street.jpg --aspect-ratio 9:16 --resolution 2k --wait --json

# 3. Cheap layer split of a flyer into 8 layers, then download them
rtst image create seedream50-flash --prompt "Separate into layers: background, the burger photo, the fries, the drink, the headline text, the price badge, the logo, the footer text" --image ./flyer.png --param layer_decomposition=true --samples 8 --wait --json
rtst image download <id>
```

## Limitations & tips

- **Max 2K.** For 4K use `seedream45` or `seedream40`.
- **Fidelity vs Pro:** Flash trades some precision for speed and price. If element placement or fine detail is off, re-run the same flags on `seedream50-pro`.
- **Transparency is image-to-transparency only:** exactly one reference, which must already have an alpha channel. For a transparent result from a text prompt use `seedream55`.
- **Layer count is decided by the prompt,** not enforced by `--samples` (unlike `seedream55`, where it is a hard cap); the quote assumes the count you pass.
- BytePlus content moderation applies; blocked prompts come back as failed jobs.
