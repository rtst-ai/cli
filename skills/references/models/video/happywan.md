# HappyWan (`happywan`, `happywanprime`)
**Provider:** Alibaba Cloud Model Studio (same backend as `wan30`) · **Underlying model:** HappyWan (`happywan`) and HappyWan Prime (`happywanprime`, the faster upstream) · **Modality:** Text-to-video, image-to-video (first + last frame), multimodal reference (images, videos, audio), **video editing and video extension** · **Audio:** Yes (native, on by default)

Alibaba's all-in-one video model with the longest clips in the catalog: 3 to 45 s at up to 1080p, with up to 20 reference images, 10 videos and 10 audio clips, plus first-class **editing** and **extension** of an existing video. Both names take exactly the same flags and prompts; `happywanprime` runs faster and costs more per second. Reach for it over `wan30` when you need clips past 30 s, 21:9, more references, or to edit or extend footage you already have; over `seedance205` when you need more than 30 s or a lower per-second price.

## rtst usage
```bash
# Generate (text, frames, or references). --duration is required.
rtst video create happywan --prompt "..." --aspect-ratio 16:9 --duration 10 --resolution 720p --wait --json

# Edit an existing video: output is as long as the input, --duration/--aspect-ratio may be omitted
rtst video create happywan --reference-video ./clip.mp4 --task-type edit \
  --prompt "In {{vid1}}, turn the daytime street into a rainy night with neon reflections. Keep everything else the same." \
  --resolution 720p --wait --json

# Extend an existing video: --duration is the length to add
rtst video create happywanprime --reference-video ./clip.mp4 --task-type extend --duration 10 \
  --prompt "Continue {{vid1}}: the car pulls away from the curb and drives off toward the sunset, camera stays low behind it." \
  --resolution 720p --wait --json
```

## Parameters (enforced by the rtst API)
- **Aspect ratios:** `21:9`, `16:9`, `4:3`, `1:1`, `3:4`, `9:16` (editing and extension jobs follow the input video's shape instead)
- **Resolutions:** `480p`, `720p`, `1080p` (pass the `p` suffix; the catalog lists them as `480`/`720`/`1080`)
- **Durations (s):** `3` to `45` (any integer in range). **`--duration` is required** (there is no default); the only exception is an edit, which renders at the input video's length.
- **Audio:** Yes, and **on by default**: the clip has sound even without `--audio` (passing it is harmless). For a guaranteed silent clip pass `--param audio=false`. Audio does not change the price.
- **Image input:** `--first-frame <file>`, `--last-frame <file>` (first-to-last interpolation), `--reference-image <file>` (repeatable, up to 20). Inputs may be local files, URLs, or existing photo ids; this model takes **ids, not URLs**, so the CLI uploads each input automatically. Every image (frames and references) must be 240 to 8000 px on each side; a smaller or larger one is refused before anything is charged.
- **Video & audio references:** `--reference-video <file>` and `--reference-audio <file>` (each repeatable, up to 10; local files, URLs, or existing ids). Each clip 2 to 45 s, 45 s combined per type; videos under 100 MB, audio under 15 MB. Confirm the live limits with `rtst model get happywan --json` → `image_capabilities.reference_videos` / `reference_audios`.
- **Prompt placeholders (required for references):** `{{img1}}`, `{{img2}}`, ... (`--reference-image` order), `{{vid1}}`, ... (`--reference-video`), `{{aud1}}`, ... (`--reference-audio`). Each type is numbered separately, so `{{img1}}` and `{{vid1}}` coexist. `{{first}}`/`{{last}}` name the frame flags; on this model the CLI rewrites them to the plain words "the first frame"/"the last frame". The provider sees the references as @Image1 / @Video1 / @Audio1; never type those yourself. A reference the prompt never mentions anchors nothing.
- **Frames OR references, not both:** `--first-frame`/`--last-frame` cannot be combined with any reference image, video or audio in one job (the API refuses the request before anything is charged).
- **Task type (`--task-type generate|edit|extend`):** sent as `video_task_type` (`video_generation`, `video_editing`, `video_extension`). If you leave it out, rtst classifies the intent from your prompt wording; declaring it is the deterministic option.
  - **Edit:** needs `--reference-video`. Output length and shape match the source, so `--duration` and `--aspect-ratio` can be omitted (and are ignored). Other references (images, audio) may ride along.
  - **Extend:** needs `--reference-video` and **only** that: reference images or audio are refused on a declared extension. `--duration` is required and sets how much to add; the shape follows the source.
  - A declared edit or extend without `--reference-video` is refused before anything is charged.
- **Prompt length:** up to 25,000 characters (longer is refused, not truncated).
- **Not supported:** `seed`.
- **Moderation:** photos and videos are content-moderated (public figures rejected).

## Pricing
Billed per second, by output resolution. Input video seconds are billed too.

| | 480p | 720p | 1080p |
|---|---|---|---|
| `happywan` (credits/s) | 7 | 13 | 26 |
| `happywanprime` (credits/s, output) | 9 | 18 | 36 |

- Examples: `happywan` 10 s 720p = 130 credits; `happywanprime` 10 s 1080p = 360 credits; `happywan` 45 s 1080p = 1,170 credits.
- **Edit:** billed off the input video's length, as input seconds plus the same number of output seconds. `happywan` editing a 10 s clip at 720p = 260 credits, whatever `--duration` says.
- **Extend:** input seconds plus the added seconds. `happywan` extending an 8 s clip by 5 s at 720p = 169 credits.
- `happywanprime` bills input video at a lower rate than its output (editing a 5 s clip at 720p = 145 credits).
- `--estimate` on `video create` prices the output only and needs `--duration`, so for an edit or extension use `rtst video cost` with the input length instead:
  ```bash
  rtst video cost happywan --duration 10 --resolution 720p --task-type edit --input-video-duration 10 --json
  ```
  (`video cost` requires `--duration` even for an edit; any value works there, the input length decides.)

## How to prompt it
HappyWan prompts like Wan 3.0: a director-style paragraph.

**Subject (with description) → Scene → Motion → Camera / shot language → Lighting & style → Sound**

- **Subject:** concrete appearance and wardrobe. With references, give each one a role: "the man from {{img1}} holds the bottle from {{img2}}"; "she dances like the performer in {{vid1}}"; "speaking in the voice of {{aud1}}".
- **Motion:** specific verbs and pacing (`slowly`, `suddenly`, `gently`); one main action per shot.
- **Shot language:** shot size (`close-up`, `medium shot`, `wide shot`), angle (`low angle`, `over-the-shoulder`, `top-down`) and moves (`push in`, `pull back`, `pan left`, `tracking shot`, `orbit`, `handheld`, `static shot`).
- **Multi-shot:** with up to 45 s you can write a real sequence. Describe shots in order, optionally with rough timings ("Shot 1 (0 to 6 s): ... Shot 2 (6 to 14 s): ..."), and repeat the key subject description at each cut.
- **Lighting & style:** time of day, light quality, color grade, film or animation style.
- **Sound:** audio is on by default, so describe it: ambience, SFX, music mood, and dialogue in quotes with who speaks it ("the chef says: \"Eat while it's hot.\"").

**Editing:** keep it surgical. One change per job, and say what stays: `In {{vid1}}, <change>. Keep everything else the same.` Works for restyling, replacing or adding a subject or object, removing something, or changing the weather, time of day or soundtrack.

**Extension:** describe what happens *next*, reusing the source's subject, setting and lighting wording so the join is seamless.

## Example prompts
```bash
# 1. Long multi-shot sequence with dialogue (45 s, the model's ceiling)
rtst video create happywan --prompt "Shot 1 (0 to 10 s): wide shot of a fishing village at dawn, mist on the harbor, gulls calling. Shot 2 (10 to 25 s): medium tracking shot of an old fisherman in a yellow oilskin coat walking along the pier with a coil of rope, boots thudding on wet planks. Shot 3 (25 to 45 s): close-up as he looks at the sky and says: \"Storm's coming by noon.\" Slow push in on his weathered face. Soft cold morning light, muted blue-green grade, 35mm film look, waves lapping and distant bell buoy." --aspect-ratio 21:9 --duration 45 --resolution 720p --wait --json

# 2. Character + product + voice reference
rtst video create happywanprime \
  --reference-image ./host.png --reference-image ./headphones.png --reference-audio ./voiceover.mp3 \
  --prompt "The presenter from {{img1}} picks up the headphones from {{img2}} in a bright minimal studio, puts them on and delivers the lines from {{aud1}} to camera with a relaxed smile. Medium shot, slow push in, soft key light, clean commercial look." \
  --aspect-ratio 9:16 --duration 12 --resolution 1080p --wait --json

# 3. Edit existing footage (output matches the input's length and shape)
rtst video create happywan --reference-video ./beach.mp4 --task-type edit \
  --prompt "In {{vid1}}, change the season to winter: snow on the sand and a pale overcast sky. Keep the people, their motion and the camera move the same." \
  --resolution 720p --wait --json
```

## Limitations & tips
- **`--duration` is mandatory** for generation and extension; a missing one is refused rather than defaulted.
- **Prototype at 480p, finish at 720p or 1080p:** price roughly doubles from 480p to 720p and again to 1080p, and scales with length. Preview with `--estimate`, or `rtst video cost` for edits and extensions.
- `happywan` vs `happywanprime`: same request contract; Prime is faster and costs roughly 30 to 40% more per output second. Draft on `happywan`, use Prime when turnaround matters.
- Long clips (30 to 45 s) raise the chance of drift; anchor recurring characters with `--reference-image` and keep their description identical in every shot.
- Pick one route per job: frames (precise start/end composition) or references (identity, product, voice, motion). To combine them, generate with references first, then use a frame from that result in a second job.
- Compared with `wan30` (same backend): HappyWan adds 21:9, up to 45 s, larger reference budgets, and editing/extension; Wan 3.0 is slightly cheaper per second and accepts 2 s clips. Compared with `seedance205`: HappyWan runs longer and costs less per second; Seedance 2.5 takes more reference images (30). Compared with `seedance26`: HappyWan runs longer and costs less; Seedance 2.6 adds 4K and stronger motion, and `seedance26flash` costs about the same as `happywan` at 720p (less while its discount runs).
