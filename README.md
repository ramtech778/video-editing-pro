# Video Editing Pro — Claude Skill

A professional AI-powered video editing skill for Claude / Claude Code. Analyze videos frame by frame, explain editing techniques, build CapCut and Alight Motion tutorials, plan 9:16 Reels & Shorts, grade color cinematically, and generate FFmpeg commands — with free and open-source tools only.

- **Platform:** Claude AI / Claude Code
- **Compatibility:** Android, PC, VPS
- **Cost:** Free and open-source tools preferred. No paid APIs required.
- **Languages:** Bengali, Hindi, English (including Roman Bengali / Banglish)

## What it does

1. Analyzes uploaded videos frame by frame (observed vs. assumed, never invented)
2. Explains editing techniques: transitions, keyframes, masking, overlays, effects
3. Creates CapCut and Alight Motion tutorials (Android-friendly, tap-by-tap)
4. Generates professional 9:16 Reels / Shorts editing plans with timestamps
5. Generates cinematic color grading settings
6. Suggests background music and sound effects (free sources)
7. Creates text animation and subtitle instructions
8. Generates editing timelines with timestamps
9. Compares original editing vs. recreated editing, with fixes
10. Suggests free video editing tools
11. Generates FFmpeg commands for video processing
12. Creates professional editing workflows
13. Explains how to recreate any uploaded reference video
14. Creates animated map videos with mapcast — globe dives, country highlights, flag maps, old paper maps, data maps (GDP, population) in 16:9 / 9:16 / 1:1 / 4:5

## Installation

### Claude Code (recommended)

```bash
# 1. Copy the skill folder into your Claude skills directory
cp -r video-editing-pro ~/.claude/skills/

# 2. Restart Claude Code — the skill is discovered automatically.
#    (Or run /skills in Claude Code to verify it is listed.)
```

### Claude.ai (web / desktop app)

1. Open **Settings → Skills** (or your project's skills section).
2. Upload the `video-editing-pro` folder (or the ZIP — unzip it first).
3. Start a chat and ask a video editing question; Claude loads the skill automatically when relevant.

### Manual / project-local install

```bash
# Use the skill only inside one project:
cp -r video-editing-pro /path/to/your-project/.claude/skills/
```

### Verify the install

Ask Claude:

> "What video editing skills do you have?"

It should describe Video Editing Pro and offer to analyze a video, plan a Reel, or write FFmpeg commands.

## File structure

```
video-editing-pro/
├── SKILL.md                  # Main skill (loaded first; keep it concise)
├── README.md                 # This file — installation & usage
├── references/
│   ├── capcut-guide.md       # CapCut (Android/PC) — tools, steps, limits
│   ├── alight-motion-guide.md# Alight Motion — keyframes, masking, presets
│   ├── ffmpeg-guide.md       # FFmpeg commands — trim, crop, 9:16, subtitles
│   ├── cinematic-effects.md  # Color grading recipes & effect settings
│   ├── reels-workflow.md     # Full Reels/Shorts production workflow
│   └── mapcast-guide.md      # Animated map videos — scenes, cameras, data maps
└── examples/
    ├── video-analysis.md     # Example frame-by-frame analysis
    ├── editing-prompt.md      # Example prompts (EN / BN / HI)
    ├── reels-workflow.md     # Example 30s Reel plan with timeline
    └── map-video.md          # Example map video — globe dive into Bangladesh
```

## How it works (progressive disclosure)

1. `SKILL.md` is always loaded — it holds the core rules and workflow.
2. Reference files are loaded **only when needed** (e.g. CapCut steps load `references/capcut-guide.md`, FFmpeg loads `references/ffmpeg-guide.md`). This keeps context small.
3. Example files show the exact output format to copy.

## Example prompts

**Analyze a video**

> "Ei video ta analyze koro — ki ki editing technique use hoyeche, ar CapCut e kivabe recreate korbo?"
> (Analyze this video — which editing techniques were used, and how do I recreate it in CapCut?)
> *Attach the video.*

**Plan a Reel**

> "Make a 30-second 9:16 Reel editing plan for a Bengali motivational video — hook, timeline, transitions, music, captions."

**Color grading**

> "Give me a cinematic teal-and-orange color grading recipe for a sunset travel video, with CapCut settings."

**FFmpeg**

> "FFmpeg command dao — 16:9 video ke 9:16 Reels format e convert koro, 1080x1920, 30fps, bina re-encode quality loss e."

**Map video**

> "Globe theke Bangladesh e dive koro, flag style e, 9:16 Shorts er jonno."
> (Globe dive into Bangladesh, flag style, for a 9:16 Short.)

**Compare edits**

> "Compare my recreated edit with the original reference video and tell me the top 3 fixes."

More prompts (English / Bengali / Hindi): `examples/editing-prompt.md`.

## Rules the skill follows

- Never invents details about an uploaded video — observed vs. assumed is always separated.
- Prefers free & open-source tools; always offers a free alternative to any paid feature.
- Android-friendly tap-by-tap steps, with PC/VPS equivalents.
- Includes error handling and troubleshooting for exports, sync, and FFmpeg.
- No paid APIs required.

## Troubleshooting the skill itself

| Problem | Fix |
|---|---|
| Skill not listed in Claude Code | Check the folder is at `~/.claude/skills/video-editing-pro/` and contains `SKILL.md`; restart Claude Code |
| Claude ignores the skill | Mention it directly: "Use the video-editing-pro skill…" |
| YAML frontmatter error | `SKILL.md` must start with `---`, a `name:` and a `description:`, then `---`. Validate with any YAML linter |
| Reference file not found | Keep the `references/` and `examples/` folders next to `SKILL.md` — do not rename them |

## License

Free and open source. Use, share, and modify freely. Attribution appreciated but not required.
