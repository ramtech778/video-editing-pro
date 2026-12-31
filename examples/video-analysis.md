# Example: Frame-by-Frame Video Analysis

**Input:** user uploads a 20-second vertical motivational video (village sunrise, young man walking, Bengali text, folk music).

## Overview

- **Duration:** 0:20 | **Format:** 9:16 vertical, 1080×1920, 30 fps
- **Pacing:** slow → builds to an energetic finish; cuts every 3–4 s
- **Mood:** hopeful, emotional, sunrise optimism

## Scene breakdown

| Time | Observed | Likely technique |
|---|---|---|
| 0:00–0:03 | Village sunrise, orange sky, silhouette of trees | Slow zoom-in (Ken Burns, 100% → 110%); warm grade |
| 0:03–0:08 | Young man walking toward camera/light, slow motion | Speed ramp 0.5×; glow effect on the light; fade transition in |
| 0:08–0:14 | Close-up, face lit, text "হার মানবে না, এগিয়ে যাও" appears word by word | Text pop animation, word-by-word reveal; vignette |
| 0:14–0:20 | Wide shot, man reaches the light, music swells, text holds, fade to end | Zoom-out; music crescendo; fade-out to black |

## Editing techniques used

- **Transitions:** fade (0:03), hard cut on the beat (0:08, 0:14)
- **Keyframes:** zoom-in on scene 1, zoom-out on scene 4
- **Text animation:** pop-in, word-by-word (likely CapCut Text → Animation → Pop, or Alight Motion keyframes)
- **Color grading:** warm golden recipe — Temp +12, Contrast +10, Saturation +8, Highlights +10 (see `references/cinematic-effects.md` → Warm & Golden)
- **Audio:** folk music, ~90 BPM, swells at 0:14; no SFX except a soft whoosh at 0:08

## Recreation plan (CapCut, Android)

1. New project → 9:16 → import 4 clips in order (sunrise, walking, close-up, wide).
2. Clip 1: keyframe Scale 100% → 110% over 3 s.
3. Clip 2: Speed → Curve → 0.5×; Effects → Glow 30.
4. Clip 3: Text → "হার মানবে না, এগিয়ে যাও" → Animation → Pop; split text into 2 lines.
5. Clip 4: keyframe Scale 110% → 100%; Audio → fade out last 2 s.
6. Adjust (all clips): Brightness −2, Contrast +10, Temp +12, Saturation +8.
7. Export 1080p, 30 fps.

## Checklist

- [ ] 4 clips trimmed to 3 s / 5 s / 6 s / 6 s
- [ ] Zoom keyframes on clip 1 and 4
- [ ] Text pop on clip 3
- [ ] Warm grade applied to all clips
- [ ] Music fades out at the end

> **Note:** everything under "Observed" is visible in the video. Everything under "Likely technique" is an expert inference — the same look can be made more than one way.
