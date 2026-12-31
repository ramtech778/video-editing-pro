# Cinematic Effects & Color Grading

Color grading is the fastest way to make a video look professional. Every recipe below gives: (a) the **look**, (b) **generic values** (works in DaVinci Resolve / Kdenlive / any Adjust panel), and (c) **CapCut Adjust values**.

General rules:
- Grade *after* cutting, *before* adding text overlays.
- Never push Saturation above +25 or Contrast above +30 — skin turns plastic.
- Grade on a calibrated screen if possible; phone screens over-saturate by default.
- Apply the same recipe to every clip in a project, then tweak per clip ±5.

## 1. Teal & Orange (blockbuster / travel / action)

The classic cinematic look: cool teal shadows, warm orange skin/highlights.

| Setting | Generic | CapCut Adjust |
|---|---|---|
| Temperature | −8 (cool) | Temp −8 |
| Tint | +4 (magenta) | Tint +4 |
| Contrast | +15 | Contrast +15 |
| Saturation | −5 | Saturation −5 |
| Highlights | −12 | Highlights −12 |
| Shadows | +12 | Shadows +12 |
| Vibrance / HSL | Teal shadows, orange mids | Filter: Cinematic 60% |
| Vignette | 0.3 | Effect: Vignette 30 |

Alight Motion: Adjust Colors (Temp −0.08, Contrast +0.15, Saturation −0.08) + HSL effect (shift shadows toward teal, highlights toward orange) + Vignette 0.3.

## 2. Moody / Dark Cinematic (music video, thriller)

| Setting | Generic | CapCut Adjust |
|---|---|---|
| Exposure / Brightness | −10 | Brightness −10 |
| Contrast | +20 | Contrast +20 |
| Saturation | −15 | Saturation −15 |
| Temperature | −5 | Temp −5 |
| Highlights | −20 | Highlights −20 |
| Shadows | −5 | Shadows −5 |
| Grain | +0.1 | Effect: Film grain 40 |
| Vignette | 0.5 | Effect: Vignette 50 |

Tip: crush the blacks slightly (Shadows −5) but keep detail in faces — lift Shadows back to +5 on close-ups.

## 3. Warm & Golden (sunset, wedding, nostalgia)

| Setting | Generic | CapCut Adjust |
|---|---|---|
| Temperature | +12 (warm) | Temp +12 |
| Tint | +2 | Tint +2 |
| Contrast | +8 | Contrast +8 |
| Saturation | +10 | Saturation +10 |
| Highlights | +8 (golden glow) | Highlights +8 |
| Shadows | +8 | Shadows +8 |
| Filter | Warm / Golden Hour 50% | Filters → Warm 50% |

## 4. Clean / Bright (vlog, product, tutorial)

| Setting | Generic | CapCut Adjust |
|---|---|---|
| Brightness | +8 | Brightness +8 |
| Contrast | +5 | Contrast +5 |
| Saturation | +8 | Saturation +8 |
| Temperature | 0 | Temp 0 |
| Sharpness | +15 | Sharpen +15 |
| Highlights | −5 | Highlights −5 |
| Shadows | +10 | Shadows +10 |

## 5. Vintage / Film (retro, 90s, lo-fi)

| Setting | Generic | CapCut Adjust |
|---|---|---|
| Temperature | +5 | Temp +5 |
| Contrast | −10 (faded) | Contrast −10 |
| Saturation | −20 | Saturation −20 |
| Highlights | +10 (faded whites) | Highlights +10 |
| Shadows | +15 (lifted blacks) | Shadows +15 |
| Grain | +0.15 | Effect: Film grain 60 |
| Vignette | 0.4 | Effect: Vignette 40 |
| Filter | Retro / Vintage 60% | Filters → Retro 60% |

## 6. Neon / Cyberpunk (night city, gaming)

| Setting | Generic | CapCut Adjust |
|---|---|---|
| Temperature | −15 (cold blue) | Temp −15 |
| Tint | +8 (magenta) | Tint +8 |
| Contrast | +18 | Contrast +18 |
| Saturation | +20 | Saturation +20 |
| Highlights | −5 | Highlights −5 |
| Glow | Add glow effect | Effect: Glow 40 |
| HSL | Boost blues & magentas | Filter: Cyber 60% |

## Effect settings (exact values)

| Effect | When to use | Settings |
|---|---|---|
| **Shake** | Impact, punch, beat drop | Intensity 8–12, duration 0.2–0.4 s only |
| **Flash** | Transition, beat hit | White frame 0.1 s, or Flash effect 100% |
| **Zoom punch** | Emphasize a word/action | Scale 100% → 120% in 0.3 s, ease out |
| **Speed ramp** | Action, sports, dance | 0.3× slow → 2× fast → normal (see app guides) |
| **Blur (background)** | 16:9 clip in 9:16 | Blur 40–60, behind the main clip |
| **Chromatic aberration** | Glitch, retro, impact | Offset 3–5 px, 0.2 s |
| **Glow** | Neon text, night scenes | Radius 15–20, Intensity 1.2–1.5 |
| **Film grain** | Cinematic finish | 0.05–0.12 (subtle); never above 0.2 |
| **Vignette** | Focus the eye | 0.3–0.5; 0.6+ looks heavy |
| **Light leak** | Dreamy, wedding, sunset | Overlay, Blending: Screen, Opacity 30–50% |

## Matching a reference video's grade

1. Screenshot 3 frames: a shadow area, a skin tone, a highlight.
2. Identify: warm or cool overall? High or low contrast? Saturated or muted?
3. Pick the closest recipe above, then adjust one setting at a time until the screenshot and your frame match side by side.
4. Save the final values as a preset (CapCut: save Adjust as a filter preset; Alight Motion: save as effect preset; DaVinci: save as PowerGrade).

## Common mistakes

- Grading each clip differently → the video feels inconsistent. Use one recipe for the whole project.
- Over-sharpening (above +25) → halos around edges.
- Crushing shadows to pure black in every shot → faces lose detail.
- Using 3+ heavy effects on one clip → render lag and a messy look. One hero effect per moment.
