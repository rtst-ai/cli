# Nano Banana 3 (`nanobanana3`)

**Provider:** Google (served through Vertex AI) · **Underlying model:** Nano Banana 3 (`gemini-nano-banana-3`) ·
**Modality:** text-to-image / image editing

The newest and largest-canvas member of the Nano Banana family: text-to-image and editing from up to 14 reference images, at 1K, 2K, 4K or **8K**, in 14 aspect ratios including extreme banners (4:1, 8:1) and tall strips (1:4, 1:8). It runs a short reasoning pass before rendering, so it follows long, multi-part briefs well. Reach for it when you need very high resolution (8K), a large set of references, or an extreme aspect ratio. At current prices it is also cheaper per image than `nanobanana2` and `nanobananapro` at the tiers they share, so it is a strong default for the family; use base `nanobanana` for quick, simple edits.

## rtst usage

```bash
rtst image create nanobanana3 --prompt "..." [--image <file-or-url> ...] [--aspect-ratio 16:9] [--resolution 1K|2K|4K|8K] [--samples N] --wait --json
```

Preview the price first (free): add `--estimate` to the same command, or run `rtst image cost nanobanana3 --resolution 4K --samples 2`.

## Parameters (enforced by the rtst API)

- **Aspect ratios (`--aspect-ratio`):** `1:1` (default), `2:3`, `3:2`, `3:4`, `4:3`, `4:5`, `5:4`, `9:16`, `16:9`, `21:9`, `1:4`, `4:1`, `1:8`, `8:1`.
- **Resolutions (`--resolution`):** `1K` (default), `2K`, `4K`, `8K`. Spell them in upper case exactly like this. Output size depends on the ratio, for example 1:1 is 1024x1024 at 1K and 8192x8192 at 8K; 16:9 is 1344x756 at 1K and 10880x6120 at 8K.
- **Samples (`--samples`):** 1 to 4. At `8K` only **one image per request** (`--samples 2` with `--resolution 8K` is rejected before any charge).
- **Reference images (`--image`):** 0 to 14, repeatable, local files auto-upload. One image is edited; several are combined (subject, outfit, style, background, logo).
- **Output format (`--output-format`):** `png` (default) or `jpeg`. No webp.
- **Prompt:** required.
- **Cost:** priced per image by tier: 1K 6 credits, 2K 8, 4K 16, 8K 46. Extra reference images do not change the price. Always confirm with `--estimate`.
- Live, authoritative parameter list and rules: `rtst model get nanobanana3 --json` (`params`, `param_rules`).

## How to prompt it

Write it a creative brief, not a tag list. Like the rest of the family it is editing-first and conversational, and the reasoning pass means more specific direction turns into more control.

- **Text-to-image structure:** subject, action, setting, composition (framing, camera angle), lighting, style, then any exact text. State the intended use ("a 4:1 website hero banner", "a 1:8 vertical infographic strip").
- **Edits:** name the operation, what changes, and what must stay ("replace the sky with a stormy dusk; keep the buildings, people and framing identical").
- **Many references:** refer to each input by order and role ("image 1 is the product, image 2 the logo, image 3 the color palette, images 4 to 6 are the model from three angles"). Order your `--image` flags to match.
- **Extreme ratios:** describe the layout along the long axis ("left to right: ...", "top to bottom: ..."), otherwise the model may leave large empty areas.
- **Text in the image:** put the exact copy in double quotes and say font style, weight, color and position. Keep each text block short and say which language.
- **High resolution:** 4K and 8K reward fine detail cues (materials, textures, small print) that would be lost at 1K. Get the composition right at 1K first, then re-run the same prompt at 4K or 8K.

## Example prompts

```bash
# 1. Ultra-wide 8K banner (one image per request at 8K)
rtst image create nanobanana3 --prompt "A panoramic 4:1 website hero banner. Left to right: a misty pine forest at dawn, a winding river catching golden light, a small wooden cabin with smoke rising from the chimney, snow-capped peaks on the far right. Photorealistic, soft volumetric light, rich texture detail, no text." --aspect-ratio 4:1 --resolution 8K --wait --timeout 30m --json

# 2. Multi-reference product composite at 2K
rtst image create nanobanana3 --prompt "Build an e-commerce hero: put the sneaker from image 1 on the model's feet in image 2, place the logo from image 3 small in the top-left corner, and use the color palette of image 4 for the studio backdrop. Soft three-point lighting, crisp shadows, keep the sneaker design and the model's face unchanged." --image ./sneaker.png --image ./model.jpg --image ./logo.png --image ./palette.png --aspect-ratio 4:5 --resolution 2K --wait --json

# 3. Tall infographic strip with exact text, two options
rtst image create nanobanana3 --prompt "A vertical 1:4 infographic titled \"HOW COFFEE IS MADE\" in a bold sans-serif at the top. Top to bottom, five illustrated steps with short captions: \"Harvest\", \"Dry\", \"Roast\", \"Grind\", \"Brew\". Flat illustration style, warm brown and cream palette, generous spacing, high legibility." --aspect-ratio 1:4 --resolution 2K --samples 2 --wait --json
```

## Limitations & tips

- **8K is slow and expensive:** one image per request, 46 credits each, and generation can take several minutes. Iterate at 1K (6 credits), then upscale your winning prompt. When waiting on 4K/8K, raise `--timeout` (default 15m) or poll later with `rtst image wait <id>`.
- **Resolution casing matters:** `1K/2K/4K/8K` (upper case). Lower-case tiers are for the Seedream models.
- **Output is png or jpeg only;** use jpeg to keep 4K/8K files smaller.
- **References are free to add** price-wise, but each one is another thing to reconcile. Use the ones the composition needs and label each by role.
- **Sibling choice:** `nanobanana2` also offers the 1:4 / 4:1 / 1:8 / 8:1 ratios but tops out at 4K with 6 references; `nanobananapro` tops out at 4K with 6 references and 10 aspect ratios. Only `nanobanana3` offers 8K and up to 14 references. At the time of writing `nanobanana3` quotes less per image than both at 1K, 2K and 4K; prices change, so compare with `rtst image cost <model> --resolution <tier>`.
- Google content policy applies; blocked requests come back as failed jobs. Google image outputs carry an invisible SynthID watermark.
