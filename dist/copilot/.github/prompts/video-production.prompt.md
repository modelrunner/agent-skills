---
description: "Plan, generate, assemble, and verify a finished short video or ad end to end — shot list, per-shot clips, voiceover, music, word-highlighted captions, loudness-normalized mix, and measured quality checks — through one API. Powered by ModelRunner (https://modelrunner.ai). Use when the user asks to produce a video ad, promo reel, product video, social short, or multi-shot edited video with voiceover, music, titles, or captions."
agent: agent
---

# Video Production

Produce a finished multi-shot video or short ad end to end on **[ModelRunner](https://modelrunner.ai)**
via its public MCP server: plan the shot list against live model capabilities and prices, generate
stills, clips, per-shot voice lines and music, transcribe each voice line for word-level captions,
assemble the cut with `modelrunner/video-compose`, and verify the finished MP4 with
`modelrunner/video-frames` and `modelrunner/media-measure`.

> Powered by ModelRunner — one API for image, video, audio, 3D, and text. Browse the catalog at
> https://modelrunner.ai/models

## Prerequisites

1. **The ModelRunner MCP must be connected** (tools `search`, `recommended_models`, `get_model`,
   `get_model_raw_schema`, `estimate_run_cost`, `create_upload_url`, `run_model`,
   `wait_for_request`, `list_my_requests`). Installed as a Claude Code plugin, the server is already
   wired; authorize with your ModelRunner account when prompted and keep a balance at
   https://modelrunner.ai. To add it by hand in Claude Code:
   `claude mcp add --transport http modelrunner https://mcp.modelrunner.run/mcp --header "x-modelrunner-app: modelrunner-claude-code"`.
2. **A shell** (`curl`) for uploading any local brand assets (product photos, logos, supplied audio)
   via `create_upload_url` + `PUT` (sending the exact `upload_url_headers` returned; fall back to
   `relay_upload_url` on 403 `host_not_allowed`). Never send local files as base64 when a shell is
   available.

## Step 0 — Preflight check (before any spend)

Before generating any stills, clips, or audio, call `get_model` on all three assembly utility rows:

- `modelrunner/video-compose`
- `modelrunner/video-frames`
- `modelrunner/media-measure`

If any of them returns not found, tell the user that video assembly is not yet enabled on the
catalog and stop before spending credits on upstream generations.

## Step 1 — Gather the brief

Ask once for anything missing; fill sensible defaults for taste choices and state them clearly:

- **Subject & goal** — product, offer, message, audience.
- **Runtime & shape** — default 15 s or 30 s (max 180 s), aspect ratio `9:16`, `16:9`, `1:1`, or
  `4:5`.
- **Voiceover & music** — voiceover on/off (single narrator by default), tone, music mood (or a
  supplied track URL), whether to mute generated clip sound.
- **Exact on-screen text** — product name, headlines, CTA, legal copy. Never invent claims, prices,
  or brand copy; only burn wording the user supplied or approved.
- **Local assets** — product shots, logos, reference frames (upload via `create_upload_url` first).
- **Review gates** — by default, pause for approval before generating clips, and again after
  inspecting clips before paying for audio.

## Step 2 — Pick models live and read allowed clip lengths

Never guess an `owner/alias` slug, allowed clip duration, enum, or price from memory.

1. Discover generative models with `search` (2–4 plain keywords: `"image to video"`,
   `"text to speech"`, `"music generation"`) or `recommended_models`.
2. Call `get_model` (and `get_model_raw_schema` for full enums) on every chosen `owner/alias`
   **before writing the shot list**. Note the exact durations the video model accepts (e.g.
   4/6/8 s, 5/10 s, or an integer range) and its supported aspect ratios.
3. Call `estimate_run_cost` for each planned generation using the **rendered duration**
   (`render_dur`), not the trimmed cut length (`dur`).
4. Read the live schemas and current prices of the four assembly and check rows with `get_model` /
   `get_model_raw_schema` (and `estimate_run_cost` for exact run prices):
   - `modelrunner/video-compose` (timeline assembly; read per-resolution rates live)
   - `modelrunner/video-frames` (frame extraction / contact sheets; flat per run)
   - `modelrunner/media-measure` (duration, motion, brightness, how bright and how busy the caption
     area is, loudness, silences, tempo and beats; flat per run)
   - `elevenlabs/scribe-v3/timestamps` (word-timed speech-to-text)
5. Input names differ from model to model, and a name that a model does not know can be ignored
   without an error. Take them from the live schema. These are the ones that get mixed up:
   - `kuaishou/kling-video/v3/image-to-video`: `start_image_url` (optional `end_image_url`). `duration`
     is a **string**. Set `generate_audio: false` when the voice and music come from elsewhere.
   - `kuaishou/kling-video/v4/image-to-video`: `start_image_url` (optional `end_image_url`, `middle_image_urls`)
   - `google/veo-3.1/image-to-video`: `image_url`. `first-last-frame-to-video`: `image_url` and
     `last_frame_url`. Always set `aspect_ratio`: it is 16:9 by default, whatever the picture is.
   - `bytedance/seedance-v2.5/image-to-video`: `image`. `first-last-frame`: `image` and `end_image`.
     Set `generate_audio: false` as above, and always a positive `duration`: with the default `-1`
     the model chooses the length, and with it the price.
   - `wan-video/wan/v3.0/image-to-video`: `start_image_url` (optional `end_image_url`), and
     `audio: false` when the voice and music come from elsewhere
   - `minimax/h3-lite/image-to-video`: `image_url` (optional `end_image_url`)
   - `bytedance/omnihuman/v2` (a person in a photo speaks a sound file): `image_url` and `audio_url`
   - `elevenlabs/sound-effects`: `text` (optional `duration_seconds`)
6. For more depth on one subject, call `video_production_guide` with a `topic`: `model-prompt-craft`,
   `ad-and-ugc-formats`, `taste-and-typography`, `audio-beat-and-mix`, `core-production`, or
   `nle-and-pro-finishing`. It is free. If the connected server does not accept `topic`, call it
   without one and read the part you need.

## Step 3 — Write the shot list and get approval before spending

Present one shot table before running any paid generation. Each row includes:

| Column | Rule |
|---|---|
| `n` | Shot number (used if the user asks to reshoot a specific shot) |
| `start`, `dur` | Window in the finished cut (seconds) |
| `render_dur` | Shortest legal duration `>= dur` on the chosen video model, plus trim end (tail by default; head if the action settles late) |
| `action` | Exactly one physical beat (split two beats into two rows); avoid transformation verbs ("morphs into", "turns into") |
| `look` | Lighting, palette, and time of day in **absolute** terms so later shots do not reset the visual mood |
| `vo` | One voiceover line for this shot (or empty for deliberate air) |
| `words` | Target `floor(dur * 2.5)` words (comfort 1.9–2.5 w/s; hard ceiling `dur * 2.7`) |
| `overlay` | Exact approved on-screen text or logo placement |

Show the shot table, the chosen `owner/alias` endpoints, and the estimated total USD (generations +
draft/final assembly + checks). **Stop and wait for explicit approval** before calling `run_model`.

## Step 4 — Generate stills and clips, then inspect before audio spend

1. **Opening stills first** for hero/product shots or shots where a logo/label must appear inside
   the scene. Inspect stills before animating.
2. **One clip per shot** via image-to-video from the still (or text-to-video when no still is
   needed). When shot N+1 must continue seamlessly from shot N, extract the exact last frame with:
   ```json
   { "video_url": "<clip N URL>", "positions": ["last"], "output": "frames" }
   ```
   on `modelrunner/video-frames`, and use that frame as shot N+1's starting image.
3. Submit independent shots in parallel (`run_model` with `metadata`, e.g.
   `{ "project": "<slug>", "shot": "1" }`, and a unique `idempotency_key` per run), then wait with
   `wait_for_request`. If a long video render outlasts one wait, call `wait_for_request` again — do
   not re-submit.
4. **Inspect every clip before paying for audio:**
   - Run `modelrunner/video-frames` (`{ "video_url": "<clip>", "count": 6, "output": "sheet" }`)
     and inspect the numbered, timestamped contact sheet for visual artifacts, warped text/hands,
     framing, and continuity.
   - Run `modelrunner/media-measure` (`{ "media_url": "<clip>", "step": 0.5 }`) and check:
     - `video.damaged_frames === 0`
     - `video.motion` — `0` is static, `~1` is slow movement, `5+` is lively (flag near-zero
       windows as potentially frozen)
     - `video.brightness` — catch black frames or sudden exposure/mood resets across shots
     - `video.caption_zone_brightness` and `video.caption_zone_clutter` — where text will sit in the
       lower part of the frame. White text is hard to read when brightness is above 68 or clutter is
       above 18: give the captions a dark plate (`box: "#00000099"`) or an outline (`stroke` with
       `shadow: true`)
   - Report per-clip results and spend so far. Pause for user approval or single-shot reshoots
     before moving to audio (unless waived in Step 1).

## Step 5 — Voiceover (one file per shot) and word timings

1. Generate **one voiceover file per spoken shot line** using the same pinned voice settings across
   every shot. Do not generate one continuous track for a multi-shot ad: speech bunches early and
   drifts off the cuts.
2. Measure every voice file with `modelrunner/media-measure` (`{ "media_url": "<line>", "step": 0.1 }`):
   - Verify `audio.loudness_lufs` is non-null (re-run once if silent).
   - Compute per-shot placement from `audio.duration`:
     ```text
     slack = dur - voice_duration
     at    = shot_start + 0.35 * slack
     ```
   - If `voice_duration > dur + 0.5`, shorten that line and regenerate it (never time-stretch
     speech; `video-compose` rejects voice lines that overrun the next line or video end by more
     than `0.5 s`).
   - Check gaps between lines: keep unintended silences `<= 2.5 s` mid-video and `<= 1.5 s` at the
     tail.
3. **Word timings for captions** (when captions are wanted):
   - Call `elevenlabs/scribe-v3/timestamps` on **each individual voice line** (never a looped mix;
     max 25 MB per file).
   - Pass the returned `words` array directly into `audio.voice[i].words` — timestamps stay on the
     source file's own clock, with no offset math needed.
   - Check the returned `text` against your script and fix any misheard brand name's `text` while
     keeping its `start` and `end`.

## Step 6 — Music bed (and optional SFX)

1. Generate an instrumental track (or use a supplied URL) and measure it with
   `modelrunner/media-measure` to read its true `audio.duration` and `audio.loudness_lufs`.
2. When the measurement lists beats (`audio.downbeats`, `audio.beats`; both are empty for music
   without a clear rhythm), move a cut or the end card up to 0.2 s so that it lands on a downbeat, as
   long as every voice line still fits its shot.
3. When there is a voiceover, compare the music's average `audio.vocal_band_db` with its average
   `audio.levels_db`. A difference of 3 dB or less means the music sits where speech sits: lower its
   `gain_db` to `-14` or `-15` and set `duck.depth_db` to `8`.
4. Fit it in `audio.music.segments`:
   - Longer than the cut: trim cleanly, or join an opening segment and the ending segment with
     `crossfade` so the music resolves on the end card.
   - Shorter than the cut: set `"loop": true` and add `"fade_out": 1.0`.

## Step 7 — Assemble with `modelrunner/video-compose`

Build the JSON timeline per `references/timeline-contract.md`. Key rules to get right on the first
try:

- **Draft at `480p` first**, inspect it in Step 8, fix any timing/layout issues, then
  render the final cut at `720p` or `1080p` (read live rates via `get_model`).
- **Two clocks:** `trim` and `words` are in seconds of the **source file**; `at`, `duration`,
  fades, and `captions.cues` are in seconds of the **finished video**.
- **Duration arithmetic:** a `crossfade` shortens total video length by its duration; `dip_black`
  and `dip_white` do not. Never combine `fade_in` with `transition_in` or `fade_out` before a
  `transition_in`.
- **Mix balance:** voice lines and music are normalized to −16 LUFS before `gain_db` (default music
  `gain_db: -12`, `duck.depth_db: 6`). Set `"mute": true` on clips whose generated audio is not
  wanted. Final mix targets `audio.loudness.target_lufs: -15`, `true_peak_db: -1.5`.
- **Safe areas on `9:16`:** keep titles and captions clear of the bottom ~25% and right ~12% social
  UI chrome (e.g. captions around `y: 0.72`).
- **Strict schema:** unknown fields are rejected with a 400 naming the bad field path and cost
  nothing.

## Step 8 — Verify the finished cut and report honestly

Run both checks on the composed MP4 before delivering:

1. **Visual check (`modelrunner/video-frames`):**
   - Request `{ "video_url": "<composed MP4>", "count": 12, "output": "sheet" }` (or explicit
     `times` on every title, caption cue, transition, and end card).
   - Inspect the sheet for caption/title legibility, overlap with faces or logos, clipping, framing,
     and cut continuity.
2. **Numeric check (`modelrunner/media-measure`):**
   - Request `{ "media_url": "<composed MP4>", "step": 0.5 }`.
   - Confirm `duration` matches the planned cut, `video.damaged_frames === 0`,
     `audio.loudness_lufs` is near target (about −15 to −14 LUFS), `audio.true_peak_db <= -1.0`,
     and `audio.silences` shows no unintended dead stretch (`> 2.5 s` mid-video or `> 1.5 s` at the
     tail).
3. **Deliver an honest summary:**
   - Final MP4 URL (plus stem URLs if `output.stems` was enabled), every request ID, and total
     charged USD from `list_my_requests`.
   - Measured numbers and any visual defects spotted on the contact sheet (offer single-shot
     reshoots or timeline tweaks rather than hiding issues).
   - **What was not checked:** state plainly that audio was verified numerically and not listened
     to by ear (a human should verify pronunciation, voice naturalness, music feel, mix balance,
     and beat feel before publishing), and that still frames sample moments rather than every
     single frame.

## Step 9 — Optional: finish in a video editor

Offer this when the user wants to regrade, remix, or re-edit the result.

- **Separate sound files:** set `"output": { "stems": true }` in the `video-compose` timeline. The
  voice, the music, and the remaining sound come back as three files, each as long as the video.
- **Source files:** every clip, voice line, and music file is its own request. Hand over their URLs
  together with the timeline JSON, which records every trim, position, and level.
- **Project file:** ModelRunner can turn a timeline into Final Cut Pro XML (`.fcpxml`) or
  OpenTimelineIO (`.otio`), but only for a finished **job**, such as one started with `run_recipe`,
  that contains a `video-compose` step. A `video-compose` run started with `run_model` has a request
  ID and no job, so it cannot be exported this way.
  - `GET https://modelrunner.run/jobs/<job_id>/export?format=fcpxml` (or `format=otio`), with the
    user's API key, answers with JSON. Write its `content` field to a file named after `filename`;
    the response itself is not the project file.
  - The project points to the media by URL. Download the files and relink them in the editor.
  - Animated graphics, captions, and titles arrive as plain editable titles or as markers, so their
    animation and exact styling have to be rebuilt.
  - DaVinci Resolve and Final Cut Pro read `.fcpxml`. Adobe Premiere Pro needs a converter for it.


---

# Video Assembly & Check Reference

Compact reference for the four utility rows used by the `video-production` skill. Always confirm
live fields with `get_model` / `get_model_raw_schema` if a call fails validation.

## `modelrunner/video-compose`

Flat price per run: **$0.005** (`480p`, `720p`), **$0.01** (`1080p`). Unknown fields are rejected
with a 400 naming the offending path (uncharged).

### Top-level fields

- `resolution` *(required)*: `"480p"` | `"720p"` | `"1080p"`
- `aspect_ratio` *(required)*: `"9:16"` | `"16:9"` | `"1:1"` | `"4:5"`
- `video` *(required, 1–40 items)*: ordered list of clips and stills
  - Clip: `{ "type": "clip", "url", "trim"?: { "start"?: 0, "end"?: s }, "speed"?: 0.25..4, "mute"?: false, "gain_db"?: -60..24, "audio_fade_in"?: s, "audio_fade_out"?: s, "words"?: [...], "fit"?: "cover"|"contain", "transition_in"?: { "kind": "crossfade"|"dip_black"|"dip_white", "duration": 0.1..3 }, "fade_in"?: s, "fade_out"?: s }`
  - Still: `{ "type": "image", "url", "duration": s, "motion"?: { "from": { "scale": 1..4, "x"?: 0..1, "y"?: 0..1 }, "to": { "scale": 1..4, "x"?: 0..1, "y"?: 0..1 } }, "fit"?: "cover"|"contain", "transition_in"?: ..., "fade_in"?: s, "fade_out"?: s }`
- `overlays` *(0–8)*: `{ "url", "at"?: 0, "duration"?: s, "position": "top"|"center"|"bottom"|{ "x", "y" }, "width": 0.01..1, "opacity"?: 0..1, "fade"?: s }`
- `audio`:
  - `voice` *(0–60)*: `[{ "url", "at": s, "gain_db"?: 0, "words"?: [{ "text", "start", "end" }] }]`
  - `sfx` *(0–40)*: `[{ "url", "at": s, "gain_db"?: 0 }]` (does not duck music)
  - `music`: `{ "segments": [{ "url", "trim"?: { "start"?, "end"? }, "crossfade"?: 0..10 }], "gain_db"?: -12, "loop"?: false, "fade_in"?: 0, "fade_out"?: 0, "duck"?: { "depth_db"?: 6 } }`
  - `loudness`: `{ "target_lufs"?: -15, "true_peak_db"?: -1.5 }`
- `text` *(0–50)*: `[{ "text", "at"?: 0, "duration"?: s, "position"?: "center"|..., "font"?: "inter-bold", "size"?: 0.06, "color"?: "#ffffff", "max_width"?: 0.86, "shadow"?: false, "stroke"?: 0, "stroke_color"?: "#000000", "box"?: "#00000099", "fade"?: 0 }]`
- `captions`: either `{ "words": { "per_cue"?: 3, "max_gap"?: 0.6, "highlight"?: "#ffd400" }, ...style }` or `{ "cues": [{ "text", "start", "end" }], ...style }` (default `position: "bottom"`, `size: 0.04`, `shadow: true`)
- `fps` *(default 24)*: `24` | `25` | `30`
- `background` *(default `"#000000"`)*: `#RRGGBB`
- `output`: `{ "stems"?: false, "poster_at"?: 1 }` (`stems: true` returns `[video, voice stem, music stem, sound stem]`)

### Bundled fonts

`inter-regular`, `inter-semibold`, `inter-bold`, `montserrat-regular`, `montserrat-semibold`,
`montserrat-bold`. Other scripts fall back automatically.

### Key limits

- Max output length: **180 s**.
- Max total inputs: **500 MB** (200 MB per video, 60 MB per audio/image).
- Max captions: **200 cues** or **2,000 total words** (1,000 per source).
- Voice overrun tolerance: at most **0.5 s** past the video end or into the next voice line.
- Clip trim slack: a clip up to **0.25 s** shorter than `trim.end` holds its last frame so later
  timings never shift.

### Worked example (10.6 s vertical ad)

```json
{
  "resolution": "480p",
  "aspect_ratio": "9:16",
  "fps": 24,
  "video": [
    { "type": "clip", "url": "https://media.modelrunner.ai/shot-1.mp4", "trim": { "end": 4 }, "mute": true },
    { "type": "clip", "url": "https://media.modelrunner.ai/shot-2.mp4", "trim": { "start": 0.5, "end": 4.5 }, "mute": true, "transition_in": { "kind": "crossfade", "duration": 0.4 } },
    { "type": "image", "url": "https://media.modelrunner.ai/endcard.png", "duration": 3, "motion": { "from": { "scale": 1.0, "x": 0.5, "y": 0.5 }, "to": { "scale": 1.08, "x": 0.5, "y": 0.5 } }, "fade_out": 0.4 }
  ],
  "overlays": [
    { "url": "https://media.modelrunner.ai/logo.png", "position": { "x": 0.84, "y": 0.08 }, "width": 0.16, "opacity": 0.9 }
  ],
  "audio": {
    "voice": [
      {
        "url": "https://media.modelrunner.ai/vo-1.mp3",
        "at": 0.5,
        "words": [{ "text": "Fresh", "start": 0.08, "end": 0.42 }, { "text": "every", "start": 0.46, "end": 0.78 }, { "text": "morning.", "start": 0.82, "end": 1.32 }]
      },
      {
        "url": "https://media.modelrunner.ai/vo-2.mp3",
        "at": 4.4,
        "words": [{ "text": "Zero", "start": 0.1, "end": 0.45 }, { "text": "compromise.", "start": 0.5, "end": 1.25 }]
      }
    ],
    "music": {
      "segments": [{ "url": "https://media.modelrunner.ai/music.mp3", "trim": { "end": 10.6 } }],
      "gain_db": -12,
      "fade_out": 0.8,
      "duck": { "depth_db": 6 }
    },
    "loudness": { "target_lufs": -15, "true_peak_db": -1.5 }
  },
  "text": [
    { "text": "Try it today", "at": 7.8, "duration": 2.6, "position": { "x": 0.5, "y": 0.78 }, "font": "montserrat-semibold", "size": 0.06, "color": "#ffffff", "shadow": true, "fade": 0.3 }
  ],
  "captions": {
    "words": { "per_cue": 3, "highlight": "#ffd400" },
    "position": { "x": 0.5, "y": 0.72 },
    "font": "inter-bold",
    "size": 0.042,
    "shadow": true
  },
  "output": { "stems": false, "poster_at": 1.0 }
}
```

## `modelrunner/video-frames`

Flat price: **$0.001** per run. Max **24** frames per run (video up to 200 MB / 5 min).

- `video_url` *(required)*: public HTTP(S) URL
- Provide **at most one** selector (omit all for 6 evenly spread frames):
  - `times`: array of seconds from start of file (same clock as `trim`)
  - `count`: `1..24` evenly spread frames
  - `interval`: seconds between frames starting at `0` (must yield `<= 24` frames)
  - `positions`: subset of `["first", "middle", "last"]` (`"last"` is exact last frame for chaining)
- `output`: `"frames"` (default) | `"sheet"` (single numbered, timestamped contact sheet) | `"both"`

## `modelrunner/media-measure`

Flat price: **$0.001** per run. Video up to 200 MB / 5 min; audio up to 15 min.

- `media_url` *(required)*: public HTTP(S) URL
- `step` *(default `1`, min `0.1`, max `60`, max 1,000 readings)*: seconds per reading; use `0.1`
  to pinpoint speech edges and `0.5`–`1` for an overview.
- Returns JSON `{ duration, step, video, audio }`:
  - `video`: `duration`, `width`, `height`, `fps`, `frames`, `damaged_frames`, `codec`, `motion[]`,
    `brightness[]`
  - `audio`: `duration`, `codec`, `sample_rate`, `channels`, `loudness_lufs`, `true_peak_db`,
    `levels_db[]`, `silences: [{ start, end }]`, `silence_db`, `silence_seconds`

## `elevenlabs/scribe-v3/timestamps`

Word-timed speech-to-text. Returns `{ "text": "...", "words": [{ "text", "start", "end" }] }` with
only spoken words (spaces and sound events already filtered out). Send individual voice lines
(<= 25 MB each), never a looped or repeated track.