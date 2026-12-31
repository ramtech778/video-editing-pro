# Example: 30-Second Reel Editing Plan

**Topic:** Bengali motivational Reel — "হার মানবে না, এগিয়ে যাও" (Never give up, keep moving forward)
**Format:** 9:16, 1080×1920, 30 fps | **App:** CapCut (Android) | **Music:** folk, ~90 BPM, free from YouTube Audio Library

## Timeline

| Time | Visual | Text / caption | Audio | Edit |
|---|---|---|---|---|
| 0:00–0:03 | Village sunrise, orange sky | "হার মানবে না" (big, bold) | Music starts, first beat | Zoom-in 100% → 112%; text pop; whoosh SFX |
| 0:03–0:08 | Young man walking toward light | "এগিয়ে যাও" | Music builds | Slow-mo 0.5×; glow effect; fade transition |
| 0:08–0:14 | Close-up, determined face | "স্বপ্ন দেখো" (word by word) | Beat drop | Hard cut on beat; text pop per word; shake 0.2 s |
| 0:14–0:22 | Running / working montage (3 clips, 2–3 s each) | "পরিশ্রমই সাফল্য" | Music peak | Whip-pan transitions; speed ramp 1× → 1.5× |
| 0:22–0:27 | Wide shot, man reaches the light | "তুমি পারবে" | Music swells | Zoom-out; flash on reveal |
| 0:27–0:30 | End card, sunrise held | "Follow for more ✨" | Music fades out | Fade to black; CTA text pop |

## Color grading (whole project)

Warm & Golden recipe — Temp +12, Contrast +10, Saturation +8, Highlights +10, Shadows +8, Vignette 0.3. (Full recipe: `references/cinematic-effects.md`.)

## Music & SFX

- **Music:** Bengali folk instrumental, 90 BPM, from YouTube Audio Library (search "Bengali folk" / "inspirational folk").
- **SFX:** whoosh at 0:00 and 0:14, impact hit at 0:08, riser 0:20–0:22 before the reveal.
- **Mix:** music −12 dB under any voiceover.

## Captions

- Font: bold sans (e.g. Noto Sans Bengali Bold), size 30, white fill, black stroke 4.
- Auto captions in CapCut, then fix errors manually; highlight "পারবে" in yellow.
- Keep all text inside the middle 80% safe area.

## FFmpeg alternative (finish & export on PC/VPS)

```bash
# 16:9 source -> 9:16 Reel with blurred background, 1080x1920
ffmpeg -i input.mp4 -vf "split[a][b];[a]scale=1080:1920:force_original_aspect_ratio=increase,crop=1080:1920,gblur=sigma=40[bg];[b]scale=1080:1080:force_original_aspect_ratio=decrease[fg];[bg][fg]overlay=(W-w)/2:(H-h)/2" -c:a copy reel.mp4
```

## Checklist

- [ ] Hook in first 3 s (sunrise + "হার মানবে না")
- [ ] 6 clips trimmed to the timeline above
- [ ] Zoom keyframes on 0:00 and 0:22
- [ ] Text pop on every caption
- [ ] Beat-sync cuts at 0:08 and 0:14
- [ ] Warm grade on all clips
- [ ] Music + SFX mixed, voice audible
- [ ] Export 1080p, 30 fps — watch once fully on phone before posting
