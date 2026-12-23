# Seedance 2.6 (`seedance26`, `seedance26flash`)
**Provider:** BytePlus ModelArk (ByteDance Seed) · **Underlying model:** Seedance 2.6 (`dreamina-seedance-2-6`) and Seedance 2.6 Flash (`dreamina-seedance-2-6-flash`) · **Modality:** Text-to-video, image-to-video (first + last frame), multimodal reference (images, videos, audio), **video editing and video extension** · **Audio:** Yes (native audio-video joint generation, multilingual dialogue)

The newest Seedance generation, with stronger fast motion, more polished visuals and tighter prompt following than 2.5. Both names take exactly the same flags and prompts as `seedance205` (Seedance 2.5), including editing and extension, with clips from 4 to 30 s.

- **`seedance26`** is the quality tier and the only Seedance model that renders **30 s clips in 4K** (`2160p`). It has **no 480p**; its lowest (and default) tier is 720p.
- **`seedance26flash`** is the fast, low-cost tier: 480p, 720p or 1080p. At 720p it costs about a third less than Seedance 2.5 Flash at list price (153 vs 227 credits for 10 s), which makes it the default pick for drafts, social clips and volume.

Reach for `seedance26` for hero shots, 4K, and long multi-shot sequences where motion quality matters; draft on `seedance26flash` and re-run the winner on `seedance26` with the same prompt and flags.

## rtst usage
```bash
# Generate (text, frames, or references)
rtst video create seedance26 --prompt "..." --aspect-ratio 16:9 --duration 10 --resolution 1080p --wait --json
rtst video create seedance26flash --prompt "..." --aspect-ratio 9:16 --duration 8 --resolution 720p --audio --wait --json

# Edit an existing video: output matches the source's length and shape
rtst video create seedance26 --reference-video ./clip.mp4 --task-type edit \
  --prompt "Change {{vid1}} from afternoon to a snowy evening. Keep the people, their motion and the camera move the same." \
  --resolution 1080p --wait --json

# Extend an existing video: --duration is the length to add
rtst video create seedance26flash --reference-video ./clip.mp4 --task-type extend --duration 8 \
  --prompt "Extend {{vid1}}: the cyclist crests the hill and coasts down toward the sea, camera keeps tracking from the side." \
  --resolution 720p --wait --json
```

## Parameters (enforced by the rtst API)
- **Aspect ratios:** `21:9`, `16:9`, `4:3`, `1:1`, `3:4`, `9:16` (frame, editing and extension jobs follow the input's shape instead)
- **Resolutions:**
  - `seedance26`: `720p`, `1080p`, `2160p` (4K). **No 480p**: it is refused. Without `--resolution` you get 720p.
  - `seedance26flash`: `480p`, `720p`, `1080p`. Without `--resolution` you get 480p.
  - Pass the `p` suffix or a bare number (the CLI adds the `p`); the catalog lists them as `720`/`1080`/`2160`.
- **Durations (s):** `4` to `30` (any integer in range), on both, at every resolution. Output is 24 fps.
- **Audio:** Yes, enable with `--audio`. Reference audio turns it on automatically. Audio does not change the price.
- **Image input:** `--first-frame <file>`, `--last-frame <file>` (frame interpolation), `--reference-image <file>` (repeatable, up to 10). Inputs may be local files, URLs, or existing photo ids; this model takes **ids, not URLs**, so the CLI uploads each input automatically. Images should be 300 to 6000 px per side with an aspect ratio between 0.4 and 2.5 (BytePlus limits).
- **Video & audio references:** `--reference-video <file>` and `--reference-audio <file>` (each repeatable, up to 5; local files, URLs, or existing ids). Each clip 2 to 30 s (a video you edit: 4 to 30 s), 30 s combined per type; videos under 100 MB (mp4/mov), audio under 15 MB (wav/mp3). These caps are rtst's current catalog values; confirm the live limits with `rtst model get seedance26 --json` → `image_capabilities`.
- **Prompt placeholders (required for references):** `{{img1}}`, `{{img2}}`, ... (`--reference-image` order), `{{vid1}}`, ... (`--reference-video`), `{{aud1}}`, ... (`--reference-audio`); `{{first}}`/`{{last}}` name the frame flags. Each type is numbered separately, so `{{img1}}` and `{{vid1}}` coexist. The CLI rewrites them; the model sees them as Image 1 / Video 1 / Audio 1, so never type `@Image 1` yourself. A reference the prompt never mentions anchors nothing.
- **Frames OR references, not both:** `--first-frame`/`--last-frame` cannot be combined with any reference image, video or audio in one job (the CLI stops you first).
- **Task type (`--task-type generate|edit|extend`):** sent as `video_task_type`; works exactly as on `seedance205`. Editing and extension need a reference input, normally `--reference-video`. Declaring it fixes how rtst shapes and prices the job (if you leave it out, rtst classifies your prompt). **The model itself reads the intent from the prompt**, so the wording must match: an edit needs an edit verb (add, replace, remove, change), an extension needs "extend" or "continue". A prompt that reads like the other task can fail after submission.
  - **Edit:** output length and shape match the source video; `--duration` and `--aspect-ratio` can be omitted and are ignored.
  - **Extend:** `--duration` is required and sets how much to add; the shape follows the source.
  - **First/last frame jobs:** the shape follows the frame image.
- **Not supported:** draft mode (Seedance 2.5's 480p draft then 1080p final). Use `seedance26flash` for cheap drafts instead.
- **Moderation:** reference media are content-moderated (public figures rejected); photos of people get an extra moderation pass on first use (~10 s), and the CLI waits for it.

## Pricing
Token-priced: the cost depends on resolution, length and aspect ratio, not on audio. 10 s 16:9 clips, live estimates on 2026-12-23:

| | 480p | 720p | 1080p | 2160p (4K) |
|---|---|---|---|---|
| `seedance26` | n/a | 380 | 934 | 1,517 |
| `seedance26flash` | 60 | 123 | 246 | n/a |
| `seedance205` (for comparison) | | 347 | 853 | n/a |

- Flash was on a discount when these were taken (list 75 / 153 / 307); check `--estimate` for the current price. For scale, `happywan` is 130 at 720p and `seedance25flash` 227.
- **Edit and extend** also bill the input video's seconds. Editing a 10 s clip at 720p is about 454 on `seedance26` and 146 on `seedance26flash`. `--estimate` on `video create` prices only the output, so use `rtst video cost` with the input length:
  ```bash
  rtst video cost seedance26 --duration 10 --resolution 720p --task-type edit --input-video-duration 10 --json
  ```

## How to prompt it
BytePlus has published no separate guide for 2.6; its 2.5 guide applies to both series. Write in this order and drop any part you don't need:

**Subject → Action → Scene → Style → Camera / shot cuts → Sound**

- **Subject:** who or what, with concrete attributes (age, wardrobe, material, color).
- **Bind every reference in the text, with its job.** Say what each one supplies and, if it matters, what not to take from it: "the woman from {{img1}} wears the jacket from {{img2}}; copy only the spin move from {{vid1}}, not its setting; she speaks in the voice of {{aud1}}". Several images of one character: "{{img1}} and {{img2}} are the same man, seen from the front and the side". Labels drawn inside an image are not enough; say it in the prompt.
- **Action:** one clear present-tense verb per shot. 2.6 handles fast motion well (sport, dance, fights, vehicles), so you can ask for speed and impact directly.
- **Style:** lighting first, then lens, color grade and mood. With a reference: "match the lighting and color of {{img3}}".
- **Camera:** shot size, angle and move can be written plainly (`close-up`, `low angle`, `push in`, `orbit`, `tracking shot`, `handheld`, `locked-off`). Follow an unusual term with a short explanation.
- **Timed shots for long clips:** label shots by seconds, at 1-second precision: "0-5 seconds: wide shot of ... 5-12 seconds: close-up as ... 12-20 seconds: ...". Re-state the key subject attributes at each cut. For one take, say "One continuous shot, the camera follows ...".
- **Transitions:** give both the time and the method: "At 6 seconds, a fast whip pan to the left into the next scene."
- **Sound:** with `--audio`, describe it in the prompt: music mood, sound effects, ambience, and dialogue in quotes with who speaks it. BytePlus's own shorthand also works: `(music)`, `<sound effect>`, `{dialogue}`, `【on-screen subtitle】`, e.g. `(slow piano) <rain on glass> she says: {We made it.}`. Name the language for dialogue ("she says in Spanish: \"...\""). It speaks 11 languages: Chinese, English, Spanish, Indonesian, Malay, Thai, Arabic, Portuguese, Vietnamese, Japanese and Korean. To control the track, say it outright: "No background music; only ambient and action sounds", "Do not add subtitles."
- **Phrase positively.** Describe what should be on screen. Keep hard prohibitions short and few.

**Editing:** keep it surgical and lead with an edit verb (add, replace, remove, change). One change per job, and say what stays: `In {{vid1}}, <change>. Keep everything else the same.` For a stricter lock: `Preserve the composition, camera position, lighting and performance of {{vid1}}. Only change <element>.` You can aim a change at a time range: "Change the man's action in {{vid1}} from drinking coffee to mopping the floor from 4 to 6 seconds, and leave the rest unchanged." Edits can add, replace or remove a subject or object, restyle, change weather or time of day, or swap a character for one from a reference image ("replace the character in {{vid1}} with the character from {{img1}}"), or remove or replace the music.

**Extension:** start with "Extend {{vid1}}" or "Continue {{vid1}}", then describe what happens *next*, reusing the source's subject, setting and lighting wording so the join is seamless. To add footage before the clip instead: "Extend {{vid1}} backward: ...".

## Example prompts
```bash
# 1. Fast-motion hero shot in 4K
rtst video create seedance26 --prompt "A street dancer in a red windbreaker breaks into a rapid footwork routine on a wet basketball court at night, spinning into a freeze. Low-angle tracking shot circling him, then a quick push in on the freeze. Hard sodium streetlight with blue rim light, puddle reflections, crisp 35mm look. Sneakers squeak on wet asphalt, deep hip-hop beat." --aspect-ratio 16:9 --duration 8 --resolution 2160p --audio --wait --json

# 2. 30 s timed sequence with references and dialogue (draft on Flash, then re-run on seedance26)
rtst video create seedance26flash \
  --reference-image ./chef.png --reference-image ./restaurant.jpg \
  --prompt "The chef from {{img1}} in the restaurant kitchen from {{img2}}. 0-8 seconds: wide shot, the kitchen at full service, steam and flames, the chef calls out orders. 8-18 seconds: medium tracking shot as she plates a dish with tweezers, focused. 18-30 seconds: close-up as she slides the plate to the pass and says in English: \"Table six, go.\" Warm tungsten light, shallow depth of field, clattering pans and sizzling oil, no background music." \
  --aspect-ratio 16:9 --duration 30 --resolution 720p --audio --wait --json

# 3. Swap a character in existing footage
rtst video create seedance26 --reference-video ./walk.mp4 --reference-image ./robot.png --task-type edit \
  --prompt "Replace the man in {{vid1}} with the robot from {{img1}}. Preserve the composition, camera move, lighting and walking rhythm of {{vid1}}; only the character changes." \
  --resolution 1080p --wait --json
```

## Limitations & tips
- **`seedance26` has no 480p.** Drafting at 480p belongs on `seedance26flash`; a 480p request on `seedance26` is refused before anything is charged.
- **Flash has no 4K.** 4K is `seedance26` only (up to 30 s); `seedance20` also does 4K but only to 15 s.
- **Reference budgets are smaller than Seedance 2.5's** in rtst's catalog (10 images, 5 videos, 5 audios vs 30 / 10 / 10 on `seedance205`). Scenes with many characters or products belong on `seedance205`.
- Longer is riskier: past 15 s, identity drift gets more likely. Anchor recurring characters with reference images and re-state their attributes at each cut.
- Subtitles or background music can still appear despite a prohibition; on-screen text may be misspelled; in multi-character scenes, bind each reference explicitly to avoid mix-ups.
- Editing wording on a request **without** a reference input is treated as normal generation.
- An edited clip can come out up to about 0.4 s shorter than its source.
- Compared with `happywan`: HappyWan runs to 45 s with more references (20 images) and costs less than `seedance26`; Seedance 2.6 offers 4K and stronger motion, and `seedance26flash` costs about the same as `happywan` at 720p (less while its discount runs).
