# Nano Banana — `nanobanana`
**Provider:** Google · **Underlying model:** "Nano Banana" (Gemini 2.5 Flash Image) · **Modality:** Image editing / text-to-image ·

Google's fast, conversational image model — the original "Nano Banana." It excels at **instruction-based editing**, character/subject consistency across edits, and multi-image fusion, all at low latency and cost. In rtst it's an img2img/editing model: pass `--prompt` plus one or more `--image` inputs. Use it as the everyday workhorse; step up to `nanobanana3` (newest, up to 8K and 14 references, and currently the cheapest per image of the higher tiers), `nanobanana2` or `nanobananapro` when you need higher fidelity, larger output, or the best in-image text.

## rtst usage
```bash
rtst image create nanobanana --prompt "..." [--image <file>] [--aspect-ratio 9:16] [--samples N] --wait --json
```

## Parameters (enforced by the rtst API)
- **Aspect ratios (`--aspect-ratio`):** `1:1`, `2:3`, `3:2`, `3:4`, `4:3`, `4:5`, `5:4`, `9:16` (default), `16:9`, `21:9`. The default is portrait 9:16, so pass `--aspect-ratio` for anything else.
- **Resolution:** no `--resolution` control on this model. For 2K/4K use `nanobanana2` or `nanobananapro`, for up to 8K `nanobanana3`.
- **Samples (`--samples`):** 1 to 4 variations; optional `--grid 2x2|3x3` (samples 1 only).
- **Input images (`--image <file-or-url>`):** 0 to 6, repeatable, local files auto-upload. One image: edit it; several: fuse/reference (e.g. put the subject from image 1 into the scene of image 2). Great at keeping a character consistent.
- **Cost:** preview any request for free with `--estimate`.
- Live parameter list: `rtst model get nanobanana --json`.

## How to prompt it
Prompt it like you're **giving directions to a photo editor**, not writing a caption.

- **Describe the change conversationally and reference the existing image**: "make the sky a dramatic sunset", "put this person in a business suit", "remove the passerby on the right". It's tuned to understand edits against the provided image.
- **Name what to keep.** "…while keeping her face and pose exactly the same" preserves identity through big changes.
- **Multi-image fusion:** state the roles — "combine the subject from image 1 with the background of image 2, matching the lighting."
- **Iterate in steps.** It responds well to sequential, one-change-at-a-time edits rather than a single overloaded prompt.
- **Text in image:** put the exact words in quotes (`add the text "OPEN"`). Base Nano Banana renders short strings acceptably; for dense/print-grade typography prefer `nanobananapro`.
- **Photographic control:** camera/lens/lighting terms ("85mm portrait, soft window light, shallow depth of field") steer style effectively.

## Example prompts
```bash
# 1. Simple instruction edit
rtst image create nanobanana --prompt "Replace the background with a sunlit tropical beach, keep the person's face, hair, and pose unchanged" --image ./portrait.jpg --wait --json
```

```bash
# 2. Multi-image fusion / product placement
rtst image create nanobanana --prompt "Place the sneaker from image 1 onto the model's feet in image 2, matching the studio lighting and perspective" --image ./sneaker.png --image ./model.jpg --wait --json
```

```bash
# 3. Text-to-image with photographic direction, several options
rtst image create nanobanana --prompt "A cozy corner coffee shop at golden hour, warm bokeh, 35mm, cinematic color grade, people softly out of focus" --aspect-ratio 16:9 --samples 4 --wait --json
```

## Limitations & tips
- **Fidelity vs. siblings:** base Nano Banana is fast and cheap but lower-fidelity than `nanobanana3` / `nanobanana2` / `nanobananapro`; for hero shots, fine text, or 2K to 8K output, use those (start with `nanobanana3`).
- **Text rendering** on the base model is decent for short labels but can garble long or stylized typography — prefer `nanobananapro` for posters/packaging.
- **Consistency drift:** across many sequential edits, identity can slowly shift; re-state "keep the same face" and verify.
- **No resolution tiers and a 9:16 default:** set `--aspect-ratio` explicitly, and switch to a sibling when you need a larger image.
- All Google image outputs carry an invisible SynthID watermark.
