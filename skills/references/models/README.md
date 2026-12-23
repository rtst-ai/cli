# rtst model reference

Per-model guides for driving the `rtst` CLI: what each model is, its exact
parameters, **how to prompt it well**, example prompts, and limitations. The
`rtst-generate` and `rtst-video-stitch` skills point agents here when a request
names (or would benefit from) a specific model.

> Parameters listed here are the ground truth the API enforces. You can always
> re-check live with `rtst model get <name> --json`.

## Video models

`i2v` = accepts an image input (image-to-video, e.g. `--first-frame`; "first+last"
means `--last-frame` works too). `audio` = native audio generation.

Structured-reference models (`seedance26`, `seedance26flash`, `seedance205`, `seedance25flash`, `seedance20`/`fast`/`mini`,
`happywan`, `happywanprime`, `wan30`, `minimaxh3`, `geminiomniflash`) take inputs as uploaded
ids and want each reference mentioned in the prompt via placeholders
(`{{img1}}`, `{{vid1}}`, `{{aud1}}`, ..., `{{first}}`/`{{last}}`); the CLI
handles the upload/rewrite. Seedance 2.x, HappyWan and Wan 3.0 take frames OR
references per job, not both. `ref` below = reference media beyond images
(`v` video, `a` audio). `edit/extend` = changes or lengthens an existing video
with `--reference-video` + `--task-type edit|extend`. See each model's doc and
`rtst model get <name> --json` → `image_capabilities`.

| `rtst` model | Underlying model | i2v | audio | ref | edit/extend | doc |
|--------------|------------------|-----|-------|-----|-------------|-----|
| `seedance26` | ByteDance Seedance 2.6 (720p to 4K, 30 s) | ✓ (first+last) | ✓ | v, a | ✓ | [video/seedance26.md](./video/seedance26.md) |
| `seedance26flash` | ByteDance Seedance 2.6 Flash (fast, low cost) | ✓ (first+last) | ✓ | v, a | ✓ | [video/seedance26.md](./video/seedance26.md) |
| `happywan` | Alibaba HappyWan | ✓ (first+last) | ✓ | v, a | ✓ | [video/happywan.md](./video/happywan.md) |
| `happywanprime` | Alibaba HappyWan Prime (faster) | ✓ (first+last) | ✓ | v, a | ✓ | [video/happywan.md](./video/happywan.md) |
| `seedance205` | ByteDance Seedance 2.5 | ✓ (first+last) | ✓ | v, a | ✓ | [video/seedance205.md](./video/seedance205.md) |
| `seedance25flash` | ByteDance Seedance 2.5 Flash | ✓ (first+last) | ✓ | v, a | ✓ | [video/seedance25flash.md](./video/seedance25flash.md) |
| `seedance20` | ByteDance Seedance 2.0 | ✓ (first+last) | ✓ | v, a | | [video/seedance20.md](./video/seedance20.md) |
| `seedance20fast` | ByteDance Seedance 2.0 Fast | ✓ | ✓ | v, a | | [video/seedance20fast.md](./video/seedance20fast.md) |
| `seedance20mini` | ByteDance Seedance 2.0 Mini | ✓ | ✓ | v, a | | [video/seedance20mini.md](./video/seedance20mini.md) |
| `wan30` | Alibaba Wan 3.0 | ✓ (first+last) | ✓ | v, a | | [video/wan30.md](./video/wan30.md) |
| `minimaxh3` | MiniMax H3 | ✓ (first+last) | ✓ (always on) | v, a | | [video/minimaxh3.md](./video/minimaxh3.md) |
| `geminiomniflash` | Google Gemini Omni Flash | ✓ (first+last) | ✓ (native, no flag) | v (edit) | edit | [video/geminiomniflash.md](./video/geminiomniflash.md) |
| `ltx25pro` | Lightricks LTX 2.5 Pro | ✓ (first frame) | ✓ | | | [video/ltx25pro.md](./video/ltx25pro.md) |
| `veo31` | Google Veo 3.1 | ✓ (first frame) | ✓ | | | [video/veo31.md](./video/veo31.md) |
| `vidu` | Vidu Q2 | ✓ (first+last) | ✓ | | | [video/vidu.md](./video/vidu.md) |

Not currently listed by `rtst model list` (doc kept because the CLI supports it
when the catalog offers it): `omnihuman20` talking avatar,
[video/omnihuman20.md](./video/omnihuman20.md).

## Image models

All image models take `--prompt`, `--image` (repeatable input/reference
images), `--samples`, and the catalog's `params` through `--aspect-ratio`,
`--resolution`, `--quality`, `--output-format` (others via `--param`). `refs` =
max `--image` inputs; `res` = `--resolution` values, spelled exactly as listed.

| `rtst` model | Underlying model | refs | res | doc |
|--------------|------------------|------|-----|-----|
| `nanobanana3` | Google Nano Banana 3 | 14 | 1K, 2K, 4K, 8K | [image/nanobanana3.md](./image/nanobanana3.md) |
| `nanobananapro` | Google Nano Banana Pro (Gemini 3 Pro Image) | 6 | 1K, 2K, 4K | [image/nanobananapro.md](./image/nanobananapro.md) |
| `nanobanana2` | Google Nano Banana 2 | 6 | 1K, 2K, 4K | [image/nanobanana2.md](./image/nanobanana2.md) |
| `nanobanana` | Google Nano Banana (Gemini 2.5 Flash Image) | 6 | | [image/nanobanana.md](./image/nanobanana.md) |
| `seedream55` | ByteDance Seedream 5.5 (transparency, up to 99 layers) | 10 | 1k, 1.5k, 2k | [image/seedream55.md](./image/seedream55.md) |
| `seedream50-pro` | ByteDance Seedream 5.0 Pro | 10 | 1k, 1.5k, 2k | [image/seedream50-pro.md](./image/seedream50-pro.md) |
| `seedream50-flash` | ByteDance Seedream 5.0 Flash | 10 | 1k, 1.5k, 2k | [image/seedream50-flash.md](./image/seedream50-flash.md) |
| `seedream45` | ByteDance Seedream 4.5 | 14 | 2K, 4K | [image/seedream45.md](./image/seedream45.md) |
| `seedream40` | ByteDance Seedream 4.0 | 14 | 1K, 2K, 4K | [image/seedream40.md](./image/seedream40.md) |
| `gpt26sunburst` / `gpt26flare` | OpenAI GPT Image 2.6 (GIF/SVG output) | 16 | 1K, 2K, 4K | [image/gpt26.md](./image/gpt26.md) |
| `gpt25sunburst` / `gpt25flare` | OpenAI GPT Image 2.5 | 16 | 1K, 2K, 4K | [image/gpt25.md](./image/gpt25.md) |
| `gpt20` | OpenAI GPT Image 2 | 6 | 1K, 2K, 4K | [image/gpt20.md](./image/gpt20.md) |
| `grok` | xAI Grok Image | 6 | 1k, 2k | [image/grok.md](./image/grok.md) |
| `wan27` | Alibaba Wan 2.7 image | 9 | 1K, 2K | [image/wan27.md](./image/wan27.md) |
| `z-image-turbo` | Tongyi Z-Image Turbo | text only | 1K, 1.25K, 1.5K | [image/z-image-turbo.md](./image/z-image-turbo.md) |
| `vidu` (image) | Vidu image | 7 | 1080p, 2K, 4K | [image/vidu-image.md](./image/vidu-image.md) |

See [TEMPLATE.md](./TEMPLATE.md) for the doc structure.
