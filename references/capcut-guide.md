# CapCut Guide (Android & PC)

CapCut is the recommended free editor for Reels/Shorts. Free tier covers almost everything in this skill; Pro-only features are flagged with a free workaround.

## Setup

- **Android:** Play Store → CapCut → New project → import clips. Set project ratio **9:16** first (Ratio → 9:16), resolution 1080p, 30 fps.
- **PC:** capcut.com → download → same project settings. Keyboard shortcuts: `Space` play/pause, `S` split, `Ctrl+Z` undo, `Ctrl+E` export.

## Core tools (where to find them)

| Tool | Android path | What it does |
|---|---|---|
| Split | Select clip → Split | Cut at playhead |
| Speed | Select clip → Speed → Normal / Curve | 0.1×–100×; Curve = speed ramps |
| Volume | Select clip → Volume | Clip audio 0–100 |
| Animation | Select clip → Animation → In / Out / Combo | Text/clip entrance & exit |
| Effects | Effects → Video effects / Body effects | Glitch, blur, shake, glow |
| Filters | Filters | Color looks (adjust intensity 0–100) |
| Adjust | Select clip → Adjust | Brightness, contrast, saturation, temp, tint, sharpness |
| Text | Text → Add text / Auto captions | Fonts, stroke, shadow, animation |
| Overlay | Overlay → Add overlay | Picture-in-picture, b-roll, PNG |
| Mask | Select clip → Mask | Rectangle, circle, linear, mirror |
| Keyframe | Select clip → diamond icon (◆) | Animate position/scale/rotation/opacity |
| Transition | Tap the white square between clips | Fade, zoom, glitch, whip pan |
| Audio | Audio → Sounds / Extracted / Voiceover | Music, SFX, record voice |
| Background | Select clip → Background | Blur background for 16:9-in-9:16 |
| Export | Top-right Export → 1080p, 30 fps | MP4; "Smart HDR" off for faster export |

## Common techniques (step by step)

### 1. Smooth zoom-in (Ken Burns)
1. Select clip → Keyframe ◆ at 0:00 → set Scale 100%.
2. Move playhead to clip end → add keyframe → Scale 115%.
3. CapCut auto-eases between keyframes. For a punchier zoom, use Scale 100% → 130% over 0.5 s.

### 2. Beat-sync cuts
1. Audio → add music → tap the waveform → **Beat** → Auto beat (or tap **Add beat** on each drum hit).
2. Split clips exactly on the beat markers. Cut on the beat, never half a beat late.

### 3. Text pop animation
1. Text → Add text → type → Style: bold font, white fill, black stroke 4, shadow.
2. Animation → In → **Pop** (0.3 s) → Out → **Fade** (0.2 s).
3. Keep each caption on screen 1.5–3 s, max 2 lines, lower third.

### 4. Speed ramp (velocity edit)
1. Select clip → Speed → Curve → pick **Hero** or **Custom**.
2. Custom: drag points — slow (0.3×) at the action start, fast (2×) through the middle, normal at the end.
3. Add a **Flash** or **Shake** effect at the ramp peak.

### 5. Mask wipe transition
1. Overlap two clips by 0.5 s on the timeline.
2. Top clip → Mask → **Linear** → rotate mask 90° → keyframe the mask position from left to right.
3. Add a white flash frame (0.1 s) at the wipe midpoint for polish.

### 6. Auto captions (subtitles)
1. Text → **Auto captions** → pick language (Bengali / Hindi / English supported) → Generate.
2. Select all captions → Style: font, size 28–32, stroke, background off.
3. Fix misheard words manually — auto captions are ~90% accurate, never trust them blindly.

### 7. Cinematic color (free)
1. Select clip → Adjust: Brightness −5, Contrast +12, Saturation −8, Temp −5 (cool), Tint +3, Sharpen +15, Highlights −10, Shadows +10.
2. Filters → **Cinematic** or **Movie** category → intensity 50–70%.
3. See `cinematic-effects.md` for full recipes (teal-orange, moody, vintage, warm).

## Export settings

| Use | Resolution | FPS | Bitrate |
|---|---|---|---|
| Instagram Reels / YT Shorts | 1080×1920 | 30 | High |
| WhatsApp Status | 720×1280 | 30 | Medium (smaller file) |
| Best quality archive | 1080×1920 or 4K | 30/60 | High |

## Free-tier limits & workarounds

- **Pro filters/effects:** use Adjust + a free filter at 50% instead — visually close.
- **Pro fonts:** download a free font (e.g. from Google Fonts), import via Text → Fonts → Import (PC) or use system fonts on Android.
- **Cloud storage / Pro templates:** save templates locally; build your own transitions with keyframes.
- **Watermark:** CapCut free export has no watermark on your own edits (the ending "CapCut" outro clip can be deleted — select it and tap Delete).

## Troubleshooting

- **Export stuck at 99%:** close background apps, free ≥ 2 GB storage, export at 720p, then re-export at 1080p.
- **Audio drift after speed change:** use Curve speed (keeps pitch optional) and set **Pitch** off for voice.
- **Clip looks stretched:** check Ratio is 9:16 *before* importing; use **Crop** (not stretch) to fit.
- **Auto captions wrong language:** delete captions, re-run with the correct language selected.
- **App crashes on long projects:** split the project into 2–3 parts, export each, then combine in a new project.
