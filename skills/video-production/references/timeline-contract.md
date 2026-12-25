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
