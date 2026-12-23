# Seedance 2.5 Flash (`seedance25flash`)
**Provider:** BytePlus ModelArk (ByteDance Seed) · **Underlying model:** Seedance 2.5 Flash (`dreamina-seedance-2-5-flash`) · **Modality:** Text-to-video, image-to-video (first + last frame), multimodal reference (images, videos, audio), **video editing and video extension** · **Audio:** Yes (native audio-video joint generation)

The faster, cheaper member of the Seedance 2.5 series. It takes the same requests as `seedance205` (Seedance 2.5), including editing and extension, but tops out at 720p and has smaller reference budgets. Reach for it for drafts, social clips and edits where 720p is enough; switch to `seedance205` for 1080p or heavily referenced scenes (more than 10 images or 5 videos/audio clips). Its successor `seedance26flash` ([seedance26.md](./seedance26.md)) takes the same requests, adds 1080p, and costs less (a 10 s 16:9 clip at 720p is about 153 credits at list price, 123 while discounted, vs 227 here).

## rtst usage
```bash
# Generate (text, frames, or references)
rtst video create seedance25flash --prompt "..." --aspect-ratio 9:16 --duration 10 --resolution 720p --wait --json

# Edit an existing video: output matches the source's length and shape
rtst video create seedance25flash --reference-video ./clip.mp4 --task-type edit \
  --prompt "Change {{vid1}} so it is snowing. Keep everything else the same." \
  --resolution 720p --wait --json

# Extend an existing video: --duration is the length to add
rtst video create seedance25flash --reference-video ./clip.mp4 --task-type extend --duration 8 \
  --prompt "Continue {{vid1}}: the skateboarder lands the jump and rolls out of frame, camera keeps tracking." \
  --resolution 720p --wait --json
```

## Parameters (enforced by the rtst API)
- **Aspect ratios:** `21:9`, `16:9`, `4:3`, `1:1`, `3:4`, `9:16` (frame, editing and extension jobs follow the input's shape instead)
- **Resolutions:** `480p`, `720p` only (use `seedance205` for 1080p)
- **Durations (s):** `4` to `30` (any integer in range)
- **Audio:** Yes, enable with `--audio`. Reference audio turns it on automatically.
- **Image input:** `--first-frame <file>`, `--last-frame <file>` (frame interpolation), `--reference-image <file>` (repeatable, up to 10). Inputs may be local files, URLs, or existing photo ids; this model takes **ids, not URLs**, so the CLI uploads each input automatically.
- **Video & audio references:** `--reference-video <file>` and `--reference-audio <file>` (each repeatable, up to 5; local files, URLs, or existing ids). Each clip 2 to 30 s, 30 s combined per type; videos under 100 MB, audio under 15 MB. Confirm the live limits with `rtst model get seedance25flash --json` → `image_capabilities.reference_videos` / `reference_audios`.
- **Prompt placeholders (required for references):** `{{img1}}`, ... (`--reference-image` order), `{{vid1}}`, ... (`--reference-video`), `{{aud1}}`, ... (`--reference-audio`); `{{first}}`/`{{last}}` name the frame flags. The CLI rewrites them. A reference the prompt never mentions anchors nothing.
- **Frames OR references, not both:** `--first-frame`/`--last-frame` cannot be combined with any reference image, video or audio in one job (the CLI stops you first).
- **Task type (`--task-type generate|edit|extend`):** sent as `video_task_type`; works exactly as on `seedance205`. Editing and extension need a reference input, normally `--reference-video`. Declaring it fixes how rtst shapes and prices the job (if you leave it out, rtst classifies your prompt). The model itself reads the intent from the prompt, so lead an edit with an edit verb (add, replace, remove, change) and an extension with "extend" or "continue".
  - **Edit:** output length and shape match the source video; `--duration` and `--aspect-ratio` can be omitted.
  - **Extend:** `--duration` is required and sets how much to add; the shape follows the source.
- **Moderation:** reference media are content-moderated (public figures rejected); photos of people get an extra moderation pass on first use (~10 s), and the CLI waits for it.

## How to prompt it
Prompt it exactly like Seedance 2.5; see [seedance205.md](./seedance205.md#how-to-prompt-it) for the full guide. In short:

**Subject → Action → Environment → Camera → Style → Constraints**, roughly 60 to 120 words per shot.

- Name each reference's role: "the woman from {{img1}} wearing the jacket from {{img2}}".
- One present-tense action and one camera move per shot; keep camera and subject motion in separate clauses.
- Lighting first, then lens, color and mood.
- Multi-shot: describe shots in order and re-state key attributes at each cut (roughly one shot per 4 to 8 s).
- With `--audio`, describe the soundscape; put dialogue in quotes.
- **Editing:** one change per job, `In {{vid1}}, <change>. Keep everything else the same.`
- **Extension:** describe what happens next, reusing the source's subject, setting and lighting wording.

## Example prompts
```bash
# 1. Vertical social clip with sound
rtst video create seedance25flash --prompt "A barista in a denim apron pours latte art into a white cup on a wooden counter, steam rising. Close-up, slow push in as the rosetta forms. Warm morning window light, shallow depth of field, soft cafe chatter and espresso machine hiss." --aspect-ratio 9:16 --duration 8 --resolution 720p --audio --wait --json

# 2. Character + location references
rtst video create seedance25flash \
  --reference-image ./runner.png --reference-image ./trail.jpg \
  --prompt "The runner from {{img1}} sprints up the mountain trail from {{img2}}, breath visible in the cold air. Low tracking shot from the side, then a wide aerial pull-out. Golden-hour backlight, crisp contrast, cinematic." \
  --aspect-ratio 16:9 --duration 10 --resolution 720p --wait --json

# 3. Edit existing footage
rtst video create seedance25flash --reference-video ./street.mp4 --task-type edit \
  --prompt "In {{vid1}}, replace the red car with a vintage blue convertible. Keep everything else the same." \
  --resolution 720p --wait --json
```

## Limitations & tips
- **No 1080p or 4K:** 720p is the ceiling. Draft here, then re-run the winner on `seedance205` at 1080p (same prompt and flags work).
- **Cost:** token-priced, so it varies with resolution, length and aspect ratio. A 10 s 16:9 clip at 720p is about 227 credits (vs about 347 on `seedance205`); 480p costs less than half of 720p. Preview with `--estimate` on your exact command. For editing and extension the estimate does not include the input video; use `rtst video cost seedance25flash --duration N --resolution 720p --task-type edit --input-video-duration S` for the full price.
- Smaller reference budgets than `seedance205` (10 images, 5 videos, 5 audios vs 30 / 10 / 10). Scenes with many characters or products belong on `seedance205`.
- Longer is riskier: past 15 s, identity drift and flicker get more likely. Anchor recurring characters with reference images.
- Editing wording on a request **without** a reference input is treated as normal generation.
