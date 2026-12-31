# Alight Motion Guide (Android)

Alight Motion is the best free Android app for keyframe-heavy, motion-graphics style edits (text animations, masking, vector graphics). Free tier exports with a watermark — see the workaround below.

## Setup

- **Android:** Play Store → Alight Motion → tap **+** → set **Resolution 1080×1920**, **Frame rate 30**, Background color as needed.
- **Project structure:** Layers (top = front) → each layer has **Transform** (position/scale/rotation/opacity), **Effects**, **Blending**, and **Masking**.
- **Timeline:** tap a layer to select it; drag its edges to trim; the playhead scrubs frame by frame.

## Key concepts

| Concept | Where | Notes |
|---|---|---|
| Keyframe | Select layer → tap ◆ next to a property | Every animated property needs ≥ 2 keyframes |
| Easing | Tap a keyframe → Easing graph | Ease In / Ease Out / custom curves |
| Grouping | Select layers → Group | Animate many layers as one |
| Masking | Layer → Mask → Add mask | Shape, or use another layer as mask |
| Blending | Layer → Blending & Opacity | Screen, Multiply, Overlay, Add |
| Effects | Layer → Add Effect | 100+ free effects (blur, glow, shake…) |
| Presets | Long-press a layer → Save preset | Reuse your own text/effect presets |
| Vector graphics | **+** → Shape / Drawing | Freeform shapes, arrows, lines |

## Common techniques (step by step)

### 1. Text pop / bounce (signature AM move)
1. **+** → Text → type → pick a bold font, size ~90, white fill, black stroke 6.
2. Move playhead to text start → keyframe **Scale 0%** → move 0.2 s forward → keyframe **Scale 110%** → 0.1 s later → **Scale 100%**.
3. Tap the middle keyframe → Easing → **Ease Out (bounce)**. Add a 0.1 s **Opacity 0→100%** fade at the same time.

### 2. Smooth position move (camera pan)
1. Select layer → keyframe **Position** at start (e.g. X −200 off-screen left).
2. Move 1 s forward → keyframe **Position** X 0 (center).
3. Easing: **Ease In-Out** on both keyframes. This is how lyric videos slide text in.

### 3. Mask reveal (text appears behind a shape)
1. Add a shape layer (rectangle) above the text layer.
2. Text layer → Mask → choose the shape layer as mask.
3. Keyframe the shape's **Position** so it wipes across — the text is revealed only where the shape passes.

### 4. Velocity / speed ramp
1. Select video layer → **Time** → **Speed** → add keyframes on the speed graph.
2. Slow (0.25×) on the impact moment, fast (2×) between — same idea as CapCut Curve, but with finer control.

### 5. Shake / impact effect
1. Layer → Add Effect → **Motion** → **Oscillate** (or **Camera Shake**).
2. Settings: Frequency 8, Magnitude 12, only on the 0.3 s impact window — keyframe the effect **Strength 0 → 100 → 0**.

### 6. Glow / neon text
1. Text layer → Add Effect → **Glow** → Radius 18, Intensity 1.5, color = text color.
2. Duplicate the layer, set the lower copy's Blending to **Add**, Opacity 60%.

### 7. Color grading (free)
1. Video layer → Add Effect → **Adjust Colors**: Exposure −0.1, Contrast +0.15, Saturation −0.1, Temperature −0.05.
2. Add **HSL** effect to push teal shadows / orange highlights (see `cinematic-effects.md`).
3. Add **Vignette** (Strength 0.4) + **Grain** (0.08) for a film look.

### 8. Lyric video workflow
1. Import audio → tap waveform → mark each lyric line start with a **Marker**.
2. One text layer per line, aligned to markers, each with pop-in/out keyframes.
3. Add a subtle background: blurred video or animated gradient shape.

## Export settings

- **Format:** MP4, 1080×1920, 30 fps, Quality High.
- **Free tier watermark:** Alight Motion adds a watermark on free exports. Workarounds:
  - Use the watermark area creatively — place your own logo/text over the bottom corner (it does not remove it, but it blends in).
  - Export, then crop the watermark strip in CapCut/FFmpeg (bottom ~120 px) — only if the watermark sits in a croppable margin.
  - Or pay for Premium only for final exports of important videos; do all editing free.

## Presets worth saving

- Text pop (Scale 0→110→100 + Opacity)
- Slide-in from left/right (Position keyframes + Ease In-Out)
- Shake 0.3 s (Oscillate 8/12)
- Teal-orange grade (Adjust Colors + HSL + Vignette)
- Save each as a preset: long-press layer → **Save as Preset**.

## Troubleshooting

- **Laggy preview:** lower preview quality (top bar → Preview quality → Low), or tap **Render preview** for heavy sections.
- **Keyframes not animating:** check the keyframe diamond is actually set (hollow = no keyframe), and that two keyframes have *different* values.
- **Effect missing in free version:** look for the same effect under another name (e.g. "Glow" vs "Neon"), or combine two free effects.
- **Export fails:** reduce to 720p, close other apps, clear Alight Motion cache (Settings → Clear cache).
- **Audio/video out of sync:** keep the project at 30 fps from the start; do not mix 25 fps and 30 fps clips without re-encoding.
