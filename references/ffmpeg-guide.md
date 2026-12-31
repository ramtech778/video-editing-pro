# FFmpeg Guide (PC / VPS / Termux)

FFmpeg is the free, scriptable engine for video processing. All commands below are copy-pasteable. Replace `input.mp4` / `output.mp4` with your file names. Quote paths that contain spaces: `"my video.mp4"`.

## Install

```bash
# Ubuntu / Debian VPS
sudo apt update && sudo apt install ffmpeg -y

# macOS
brew install ffmpeg

# Windows (winget)
winget install FFmpeg

# Android (Termux)
pkg install ffmpeg -y

# Verify
ffmpeg -version
```

## Basics

```bash
# Info about a file (duration, resolution, fps, codecs)
ffprobe -v error -show_entries format=duration -show_entries stream=width,height,r_frame_rate,codec_name -of default=noprint_wrappers=1 input.mp4

# Convert format without re-encoding (fast, lossless)
ffmpeg -i input.mp4 -c copy output.mkv

# Extract a single frame as a thumbnail (at 5 seconds)
ffmpeg -ss 5 -i input.mp4 -frames:v 1 thumb.jpg

# Extract audio only
ffmpeg -i input.mp4 -vn -c:a libmp3lame -q:a 2 audio.mp3
```

## Trim, cut, concat

```bash
# Trim 0:10–0:25 (fast seek: -ss BEFORE -i)
ffmpeg -ss 10 -i input.mp4 -t 15 -c copy trim.mp4

# Cut out a middle section (keep 0–10s + 25s–end) — re-encode needed
ffmpeg -i input.mp4 -filter_complex "[0:v]trim=0:10,setpts=PTS-STARTPTS[v1];[0:a]atrim=0:10,asetpts=PTS-STARTPTS[a1];[0:v]trim=25:60,setpts=PTS-STARTPTS[v2];[0:a]atrim=25:60,asetpts=PTS-STARTPTS[a2];[v1][a1][v2][a2]concat=n=2:v=1:a=1[v][a]" -map "[v]" -map "[a]" output.mp4

# Concatenate files with the same codec (list file: file 'a.mp4' per line)
ffmpeg -f concat -safe 0 -i list.txt -c copy joined.mp4
```

## Resize / crop to 9:16 (Reels & Shorts)

```bash
# 16:9 video -> 9:16 vertical, blurred background fill (best for Reels)
ffmpeg -i input.mp4 -vf "split[a][b];[a]scale=1080:1920:force_original_aspect_ratio=increase,crop=1080:1920,gblur=sigma=40[bg];[b]scale=1080:1080:force_original_aspect_ratio=decrease[fg];[bg][fg]overlay=(W-w)/2:(H-h)/2" -c:a copy reel_blur.mp4

# 16:9 video -> 9:16 vertical, hard crop (center)
ffmpeg -i input.mp4 -vf "crop=ih*9/16:ih,scale=1080:1920" -c:a copy reel_crop.mp4

# Simple resize to 720p (smaller file for WhatsApp)
ffmpeg -i input.mp4 -vf "scale=720:-2" -c:a copy small.mp4
```

## Speed, reverse, loop

```bash
# 2x speed (video + audio)
ffmpeg -i input.mp4 -vf "setpts=PTS/2" -af "atempo=2.0" fast.mp4

# 0.5x slow motion (video only; audio gets pitch-shifted, use atempo=0.5 for audio)
ffmpeg -i input.mp4 -vf "setpts=PTS*2" -af "atempo=0.5" slow.mp4

# Reverse video
ffmpeg -i input.mp4 -vf reverse -af areverse reversed.mp4

# Loop a 5s clip into a 30s video
ffmpeg -stream_loop 5 -i clip.mp4 -t 30 -c copy looped.mp4
```

## Audio: music, volume, fade

```bash
# Add background music (mix under original audio, music at 20% volume)
ffmpeg -i video.mp4 -i music.mp3 -filter_complex "[1:a]volume=0.2[m];[0:a][m]amix=inputs=2:duration=first[a]" -map 0:v -map "[a]" -c:v copy out.mp4

# Replace audio entirely with music
ffmpeg -i video.mp4 -i music.mp3 -map 0:v -map 1:a -c:v copy -shortest out.mp4

# Fade audio in (2s) and out (last 3s)
ffmpeg -i input.mp4 -af "afade=t=in:st=0:d=2,afade=t=out:st=27:d=3" -c:v copy faded.mp4

# Normalize loudness (broadcast standard)
ffmpeg -i input.mp4 -af "loudnorm=I=-16:TP=-1.5:LRA=11" -c:v copy -c:a aac normalized.mp4
```

## Subtitles & text

```bash
# Burn subtitles into the video (needs a .srt file)
ffmpeg -i input.mp4 -vf "subtitles=subs.srt:force_style='FontName=Arial,FontSize=28,PrimaryColour=&HFFFFFF&,OutlineColour=&H000000&,BorderStyle=1,Outline=2'" -c:a copy subbed.mp4

# Add a text overlay (top center, first 5 seconds)
ffmpeg -i input.mp4 -vf "drawtext=fontfile=/usr/share/fonts/truetype/dejavu/DejaVuSans-Bold.ttf:text='SUBSCRIBE':fontsize=64:fontcolor=white:borderw=3:bordercolor=black:x=(w-text_w)/2:y=100:enable='between(t,0,5)'" -c:a copy titled.mp4

# Watermark (logo PNG, bottom-right, 10px margin)
ffmpeg -i input.mp4 -i logo.png -filter_complex "overlay=W-w-10:H-h-10" -c:a copy watermarked.mp4
```

## Extract frames (for frame-by-frame analysis)

```bash
# 1 frame per second into a folder
mkdir frames && ffmpeg -i input.mp4 -vf fps=1 frames/frame_%04d.jpg

# 1 frame every 5 seconds, scaled down
mkdir frames && ffmpeg -i input.mp4 -vf "fps=1/5,scale=640:-2" frames/frame_%04d.jpg
```

## Compress & export

```bash
# High-quality 1080p H.264 for Instagram (CRF 20 = good, 18 = better, 23 = smaller)
ffmpeg -i input.mp4 -c:v libx264 -crf 20 -preset medium -c:a aac -b:a 128k -movflags +faststart out.mp4

# Small file for WhatsApp (720p, CRF 26)
ffmpeg -i input.mp4 -vf "scale=720:-2" -c:v libx264 -crf 26 -preset fast -c:a aac -b:a 96k -movflags +faststart whatsapp.mp4

# GIF from a clip (5 seconds, 480px wide)
ffmpeg -ss 2 -t 5 -i input.mp4 -vf "fps=12,scale=480:-1:flags=lanczos,split[s0][s1];[s0]palettegen[p];[s1][p]paletteuse" out.gif
```

## Troubleshooting

| Error | Cause | Fix |
|---|---|---|
| `No such file or directory` | Wrong path / spaces unquoted | Quote the path, `cd` to the file's folder first |
| `Invalid argument` | Bad filter syntax or codec | Check filter spelling; use `-vf` for video, `-af` for audio |
| `Unknown encoder 'libx264'` | FFmpeg built without libx264 | Reinstall full build, or use `-c:v mpeg4` |
| Audio out of sync after trim | `-ss` after `-i` with `-c copy` | Put `-ss` **before** `-i` for accurate seeking, or re-encode |
| Output has no audio | Forgot `-map` / audio stream dropped | Add `-map 0:a` or `-c:a copy` explicitly |
| Very slow encode | `veryslow` preset / 4K | Use `-preset fast` or `medium`; scale down first |
| `Permission denied` | Output folder not writable | `cd` to a writable folder or use `sudo` on VPS |
