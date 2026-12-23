# truckframe — the video renderer library for Logistics/Truck

`video/` is a fast, deterministic video renderer built in Truck in the
spirit of Remotion / HyperFrames / ffframes: you describe a composition
(JSON), the renderer rasterises every frame in native code (LLVM-compiled
Truck, C-level speed) and streams the raw pixels straight into an ffmpeg
subprocess — no intermediate frame files, encoding overlaps rendering.

```
video/
  anim.truck     easing, keyframes, oscillators, seeded PRNG, colours
  canvas.truck   rgb24 framebuffer, rects, round-rects, parallel bg fill
  shapes.truck   AA capsule lines, circles, rings, polygons, glows, blits
  font.truck     TFNT bitmap font: scaled captions with comic stroke
  font.bin       generated glyph masks (scripts/gen_font.py, DejaVu Bold)
  png.truck      minimal PNG writer for QA snapshots
  audio.truck    ffmpeg decode -> PCM mix with voice-ducking -> WAV
  encode.truck   popen streaming encoder (rawvideo -> H.264 + AAC)
  spec.truck     composition model: parse, validate, evaluate a frame
  render.truck   the CLI
  SPEC.md        the composition JSON contract (this file)
```

## CLI

Run from the truck project root (font lives at `video/font.bin`):

```bash
./truck video/render.truck comp.json --check                 # validate
./truck video/render.truck comp.json --info                  # summary
./truck video/render.truck comp.json --snapshot 1,4.5,9 --dir qa
./truck video/render.truck comp.json --render out.mp4        # final 1:1
./truck video/render.truck comp.json --render out.mp4 --draft  # 0.5x scale
./truck video/render.truck comp.json --bench                 # rasterizer fps
```

Flags: `--crf <n>` (default 20), `--preset <s>` (default "medium"),
`--no-audio`, `--workers <n>` (cap render threads).

Build once (fast: ~1 s for the whole library):

```bash
./truck video/render.truck -O2 -lm -o video/tf_render
```

`-O2` matters (measured: `-O1` is up to 61% slower on compute loops);
add `--unchecked` for ~8% more on raster fills. Link `-lm` for libm.

## Measured speed (2-core x86-64 sandbox, LLVM 19)

| Job | Speed |
| --- | --- |
| 1080x1920 frame, full layer stack (stickmen, particles, captions, camera) | 15.1 ms/frame = 66 fps rasterizer-only |
| 720x1280, 180-frame video, render + H.264/AAC encode | 45-47 fps (faster than real time) |
| Parallel QA snapshots (720x1280) | ~30 frames/s across workers |

## Composition JSON contract

Coordinates are **centre-origin**: `(0, 0)` is the canvas centre, `+y` is
down, sizes in composition pixels. Keyframe times are **absolute
seconds** on the master timeline. Everything is deterministic: the same
composition always produces byte-identical frames (seeded PRNG only).

```jsonc
{
  "width": 1080, "height": 1920, "fps": 30, "duration": 95,

  "background": "#101528",                          // solid, or:
  // "background": {"type": "vgrad", "color": "#16233f", "color2": "#060a14"},

  "scenes": [
    {
      "start": 0, "duration": 8,                    // master-timeline seconds
      "cam_x": 0, "cam_y": 0, "cam_zoom": 1,        // animatable camera
      "layers": [ /* bottom to top */ ]
    }
  ],

  "audio": [
    {"file": "assets/voiceover/vo-01.mp3", "start": 0.5, "volume": 1.0, "voice": true},
    {"file": "assets/bgm.mp3",  "start": 0, "volume": 0.12, "duck_to": 0.3}
  ]
}
```

### Animated properties

Every numeric property accepts either a number or a track object:

```jsonc
"x": 120,
"x": {"base": 120, "osc": {"period": 1.4, "amp": 2.5}},
"x": {"kf": [
  {"t": 0.0, "v": -220},
  {"t": 1.2, "v": -60, "ease": "back"}
]}
```

`ease` (applied on the segment INTO that keyframe): `linear`, `in`,
`out` (default), `inout`, `back` (overshoot), `bounce`, `elastic`.
Before the first / after the last keyframe the end values hold.
`osc` adds a sine wobble around the evaluated value.

Colours accept `"#rgb"` / `"#rrggbb"` or a track:
`{"kf": [{"t": 0, "color": "#16233f"}, {"t": 2, "color": "#2b1a3f"}]}`.

### Layer types

All `x`/`y`/`cx`/`cy` are the layer's CENTRE (except text and line).
Common props: `opacity` (0-1), `color`, `color2`.

| type | key props | notes |
| --- | --- | --- |
| `rect` | x, y, w, h, radius | radius > 0.5 gives a rounded rect |
| `vgrad` | x, y, w, h | vertical gradient color -> color2 |
| `circle` | cx, cy, r | anti-aliased fill |
| `line` | x1, y1, x2, y2, width | capsule with round caps, AA |
| `poly` | points: [{x, y}...] | scanline even-odd fill |
| `text` | x, y, text, size, stroke, stroke_color, align | (x, y) = anchor, y is TOP; align `left`/`center`/`right`; stroke draws a comic outline (colour = stroke_color); auto-shrinks to 92% canvas width |
| `stickman` | x, y (hip), scale, angles | see below |
| `particles` | x, y (centre), w, h (area), count, seed, size, drift_x, drift_y | seeded, twinkling |
| `image` | x, y, w, h, file | 6-bit PPM (P6) files |

### Stickman rig

`x, y` = hip position; `scale` multiplies the unit (1 unit = 100 comp px;
full figure ~2.2 units tall). Angles in **degrees from straight down**:
`lsh/lel/rsh/rel` (shoulders/elbows), `lhip/lkne/rhip/rkne` (legs),
`torso` (lean), `head` (tilt). Face: `mouth` 0..1 (closed line -> open
circle), `brow` 0..1 (raise), `look` -1..1 (eye shift). `color` = body
ink, `color2` = head fill. Prop-driven angles give walk cycles, gestures
and lip-sync.

### Camera

Per scene: `cam_x`, `cam_y` (look-at point, centre-origin) and
`cam_zoom`. Keyframe them for dolly push-ins, pull-back reveals, lateral
tracking pans and whip-zooms. Everything in the scene (including
particles and captions) moves with the camera — leave caption margins
when the camera moves.

### Audio

Each clip is decoded through ffmpeg (any format), mixed onto one 44.1 kHz
stereo master and muxed into the MP4 as AAC. Clips with `"voice": true`
duck every other clip down to that bed's `duck_to` multiplier (default
0.25) with 0.15 s fades. Volume 0..1.5.

### QA workflow (what an agent should do)

1. `--check` — validate structure, referenced files, layer sanity.
2. `--snapshot 0.2,1,2,...` — PNG frames for visual inspection (parallel
   across workers).
3. `--render out.mp4 --draft` — quick low-res pass; watch it.
4. `--render out.mp4` — final.
5. `ffprobe` the MP4: dimensions, duration, audio stream.
