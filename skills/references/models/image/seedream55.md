# Seedream 5.5 (`seedream55`)

**Provider:** ByteDance (via BytePlus ModelArk) · **Underlying model:** Dola Seedream 5.5 (`dola-seedream-5-5`) ·
**Modality:** text-to-image / image editing / layer decomposition

ByteDance's newest Seedream: more consistent editing, more realistic images and more accurate text than the 5.0 models, plus three things no other Seedream in rtst has: **native transparent and semi-transparent output from a text prompt** (`background`), **layer decomposition into up to 99 layers**, and **OCR of text layers** so in-image text can be edited later. Reach for it for product cut-outs, stickers, logos on transparency, editable poster layers, and text-accurate edits. For the cheapest high-volume runs use `seedream50-flash`; for the 5.0 precision model use `seedream50-pro`; for 4K output use `seedream45` or `seedream40`.

## rtst usage

```bash
# Generate or edit
rtst image create seedream55 --prompt "..." [--image <file-or-url> ...] [--aspect-ratio 16:9] [--resolution 1k|1.5k|2k] [--samples N] [--param background=transparent] --wait --json

# Split one image into layers (--samples = number of layers)
rtst image create seedream55 --prompt "..." --image <file> --param layer_decomposition=true --samples 8 --wait --json
rtst image download <id>
```

Preview any of these for free by adding `--estimate`, or with `rtst image cost seedream55 --resolution 2k --images 2`.

## Parameters (enforced by the rtst API)

- **Aspect ratios (`--aspect-ratio`):** `1:1`, `3:4`, `4:3`, `16:9`, `9:16`, `2:3`, `3:2`, `21:9`. If you omit it and pass an `--image`, the ratio is taken from the first image's shape (nearest of these).
- **Resolutions (`--resolution`):** `1k`, `1.5k`, `2k` (lower case). **Pass `--resolution 2k` to get 2K:** a request without `--resolution` generates at about 1024x1024 and is priced at the low tier.
- **Samples (`--samples`):** 1 to 4 images (each is a separate generation). In layer mode `--samples` means the layer count instead (see below).
- **Reference images (`--image`):** 0 to 10, repeatable, local files auto-upload.
- **Output format (`--output-format`):** `png` (default) or `jpeg`.
- **Background (`--param background=auto|transparent|opaque`):** `auto` is the default. `transparent` produces a real alpha channel (RGBA) from a text prompt or from references, and is PNG only. Not used in layer mode (layers are already transparent).
- **Prompt:** required, up to 6000 characters.
- **Layer decomposition:**
  - `--param layer_decomposition=true` with **exactly one** `--image`.
  - `--samples N` is the **layer count, 1 to 99** (values outside are clamped). The CLI sends `--samples 1` by default, which gives a single layer, so always pass `--samples` explicitly. The count is sent to the model as a cap, so you are never billed for more layers than you were quoted.
  - `--param size=1K|1.5K|2K|auto` sets the tier of the base image and layers (default `auto`, which follows the input image; `--resolution 1k` works too).
  - `--param text_recognition=true` asks for rich-text OCR on text layers (5.5 only); the recognized text is returned with each text layer.
  - Output is 1 base image plus N layers (transparent PNGs). In the job JSON the first image is the base. `rtst image download <id>` saves them all.
- **Cost (at the time of writing):** 1k and 1.5k = 3 credits per image, 2k = 5. Every reference image adds about 1 credit **per sample** (2k with one reference = 7). A layer job costs about 1 (the input image) + the base image tier + 3 per layer; 8 layers with `size` auto = 31, with `--param size=1K` = 29. Always check with `--estimate`.
- Live, authoritative parameter list and rules: `rtst model get seedream55 --json`.

## How to prompt it

- **Structure:** subject, attributes, setting, lighting, style, then constraints. Put the most important concept first. Natural sentences work better than tag lists.
- **Edits (`--image`):** use action + object + attributes ("replace the background with ...", "change the jacket to red leather", "keep the face, pose and the text unchanged"). With several references, name each by role: "Image 1 is the product, Image 2 is the background, apply the lighting of Image 3".
- **Text:** put exact copy in double quotes and say font style, color and position. To edit text already in an image: `Change "OPEN" to "CLOSED", keep the font, color and position`.
- **Transparency:** say what the subject is and that it should be isolated ("a single glass perfume bottle, isolated, no background, soft natural shadows inside the glass"). Semi-transparent materials (glass, smoke, lace) are where native RGBA shines.
- **Layers:** use the prompt to name the elements you want as separate layers ("background, the bottle, the headline text, the logo, the price badge"). Set `--samples` to roughly that number of layers, plus a little headroom.

## Example prompts

```bash
# 1. Transparent product cut-out from text (PNG with alpha)
rtst image create seedream55 --prompt "A single amber glass perfume bottle with a gold cap, isolated on a transparent background, soft studio light, realistic refractions and semi-transparent glass, no shadow on the ground" --param background=transparent --aspect-ratio 3:4 --resolution 2k --wait --json

# 2. Text-accurate edit of an existing poster
rtst image create seedream55 --prompt "Change the headline \"SUMMER SALE\" to \"WINTER SALE\" and the sky to a snowy dusk. Keep the font, color and position of all text, and keep the product unchanged." --image ./poster.png --resolution 2k --wait --json

# 3. Split a poster into editable layers with text OCR, then download every layer
rtst image create seedream55 --prompt "Separate into layers: background, the coffee cup, the steam, the headline text, the logo, the price badge" --image ./poster.png --param layer_decomposition=true --samples 8 --param text_recognition=true --wait --json
rtst image download <id>
```

## Limitations & tips

- **Max 2K.** For 4K output use `seedream45` or `seedream40`.
- **References are billed** (about 1 credit each, per sample), unlike `seedream50-flash` where they are free. For many-reference batches, compare with `rtst image cost seedream50-flash --images N`.
- **Layer mode needs exactly one `--image`,** ignores `background`, and counts layers with `--samples`. The base image is quoted at the 2K tier when `size` is `auto`; set `--param size=1K` if you want the cheaper base.
- **`--estimate` clamps out-of-range layer counts silently** (a request for 120 layers is quoted as 99), so read the quoted number.
- Transparent output is always PNG: with `background=transparent`, pass `--output-format png` or leave it out.
- BytePlus content moderation applies; blocked prompts come back as failed jobs. Read the error and rephrase.
