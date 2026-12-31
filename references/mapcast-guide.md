# Map Videos with mapcast (Animated Country Maps)

mapcast turns a small JSON **scene** into an animated map video (MP4/GIF) or still image (PNG/JPG). Use it for explainer videos, documentaries, history videos, and Shorts/Reels — e.g. a globe dive into Bangladesh, a flag highlight, or a country tour. Never draw maps by hand or write your own map code for these requests.

> **Credit:** mapcast is a separate free open-source project by 21prnv (MIT): https://github.com/21prnv/mapcast — also forked at https://github.com/ramtech778/mapcast. This guide summarizes how to use it inside this skill.

## Requirements

- Node.js 20+, FFmpeg, and Playwright Chromium (`npx playwright install chromium` once).
- First run downloads map data (~40 MB, cached in `~/.cache/mapcast`).
- If `npx` cannot find the package, run the local checkout instead: `node <checkout>/bin/mapcast.js` (a copy is at `~/workspace/mapcast`).

## Quick commands

```bash
# One-liners
npx mapcast quick India -o india.mp4
npx mapcast quick France --style flag -o france.mp4
npx mapcast quick Brazil --camera globe -o brazil.mp4     # dive in from a spinning Earth
npx mapcast quick India France Japan --camera fly -o tour.mp4
npx mapcast quick Italy --basemap paper -o italy.mp4

# From a scene file (any scene; .mp4, .gif, .png, .jpg)
npx mapcast render scene.json -o out.mp4
npx mapcast render scene.json -o out.png --at 1.2          # still at 1.2s
npx mapcast schema                                          # full scene format
```

## Scene format (the essentials)

```json
{
  "aspect": "9:16",
  "duration": 7,
  "camera": "globe",
  "highlights": [
    { "country": "Bangladesh", "style": "flag", "label": "BANGLADESH" }
  ]
}
```

| Field | Values | Default |
|---|---|---|
| `aspect` | `16:9`, `9:16`, `1:1`, `4:5` (or `width`/`height`) | `16:9` |
| `duration` | seconds | `5` (`7` for `globe`, `1 + 3` per country for `fly`) |
| `fps` | frames per second | `30` |
| `camera` | `push-in`, `zoom-in`, `globe` (3D Earth dive), `fly` (country to country), `static`, or `{ "move", "fill", "from" }` | `push-in` |
| `basemap` | `satellite`, `bluemarble`, `sentinel`, `paper` (old parchment map) | `satellite` |
| `pov` | `auto` (the highlighted country's official borders), `default`, or a code like `ind`, `chn`, `pak` | `auto` |
| `effects.grade` | `natural`, `muted`, `mono` | `natural` |
| `effects.vignette` | 0 to 1 | `0.45` |
| `effects.blur` | 0 to 1 (soft-focus edges) | `0` |
| `effects.grid` | `true` or `{ "step", "color", "opacity" }` | off |
| `effects.borders` | `true` (neighbouring country borders) | on for `paper` and states |

### Each highlight

| Field | Values | Default |
|---|---|---|
| `country` | name (`"Bangladesh"`) or ISO code (`"BD"`, `"BGD"`) | `country` or `region` required |
| `region` | a state/province: `"California"`, `"Kerala"`, `"US-CA"`, `"IN-MH"` | — |
| `style` | `solid` (tinted fill), `highlight` (rest of the world grey), `outline`, `flag` (flag over the terrain) | `solid` |
| `color` | any CSS colour (`"#c8102e"`, `"gold"`) | distinct colour per country |
| `label` | text, or `false` for none | country name |
| `labelAnim` | `rise`, `type` (typewriter), `spread`, `slide`, `pop` | `rise` |
| `labelSize` | multiplier, e.g. `0.7` or `1.3` | `1` |
| `labelFont` | `sans`, `serif`, or any font name | `sans` (`serif` on paper) |
| `capital` | `true` for the capital, or a city name like `"Dhaka"` | off |
| `start` | seconds when this country starts animating | staggered automatically |

## Request → scene mapping

| User says | Set |
|---|---|
| a colour ("in green", "gold") | `highlights[].color` |
| "with its flag" | `style: "flag"` |
| "everything else dark/grey", "spotlight" | `style: "highlight"` |
| "just the outline/border" | `style: "outline"` |
| "old map", "history", "parchment" | `basemap: "paper"` |
| "from space", "spinning globe", "dive in" | `camera: "globe"` (7 s default) |
| "zoom in from far away" | `camera: "zoom-in"` |
| "tour", "travel from X to Y" | `camera: "fly"`, highlights in visiting order |
| a state/province | `region:` instead of `country` |
| "no movement" | `camera: "static"` |
| Shorts / Reels / TikTok / vertical | `aspect: "9:16"` |
| Instagram post | `aspect: "4:5"` or `"1:1"` |
| "mark the capital" | `capital: true` |
| "show Dhaka / any city" | `capital: "Dhaka"` |
| "cinematic", "documentary" | `effects: { "blur": 0.7, "grid": true }` |
| "typewriter text" | `labelAnim: "type"` |
| "no text" | `label: false` |
| second line ("BANGLADESH\n1971") | `label: "BANGLADESH\n1971"` |
| "compare by GDP/population/..." | `data: { values, title, unit }` (see below) |

## Data maps

Colour countries by a number, with a legend:

```json
{
  "data": {
    "title": "Population (millions)",
    "unit": "M",
    "scheme": "blues",
    "values": { "India": 1441, "China": 1425, "Bangladesh": 173 }
  }
}
```

- `"labels": "value"` (number only) or `"labels": "both"` (name over number).
- Schemes: `reds`, `blues`, `greens`, `heat`, `purples`, `diverging`, or a list of colours. Use `reds`/`heat` when high is bad (unemployment), `greens`/`blues` when high is good or neutral (GDP, population), `diverging` for values around zero.
- **Only use numbers the user gave you or that you can cite with source and year. Never invent values to fill a map.**

## Workflow: preview before the full render

Rendering takes 10–60 seconds, so check one frame first:

```bash
npx mapcast render scene.json -o preview.png        # final frame
npx mapcast render scene.json -o early.png --at 0.5 # early frame (motion check)
```

Check: right country highlighted? Label readable and inside the country? Colours as asked? If a label spills out of a small country, set `labelSize` (0.7–1.3), shorten the text (`label: "UAE"`), or drop it (`label: false`). Adjust and preview again, then render the video.

## Using a map clip inside a CapCut / Alight Motion edit

1. Render the map clip in 9:16 (same aspect as your project).
2. Import it as a normal clip — use it as the **hook (0–3 s)**: globe dive → land on the country → hard cut to your main footage.
3. Add your voiceover/Bengali text on top; keep the map clip's own label, or set `label: false` and add your own styled text in CapCut.
4. Match the grade: map clips are satellite-natural; apply your project's grading recipe lightly (see `cinematic-effects.md`) so the cut feels seamless.

## Credits & rules

- After every render mapcast prints an imagery credit line (e.g. "NASA Blue Marble (public domain, via NASA GIBS)"). **Tell the user to include it where they publish** — Sentinel-2 imagery legally requires it.
- For data maps, name the data source too, so the user can credit it.
- **Disputed borders:** by default (`pov: "auto"`) borders are drawn the way the highlighted country officially draws them. For a neutral view use `pov: "default"`. Mention this when the highlighted country has disputed borders (India, Pakistan, China, Israel/Palestine, Morocco/Western Sahara, Cyprus, Serbia/Kosovo, Russia/Ukraine, Taiwan). When two of these appear together, `pov: "default"` is the neutral choice.
- **Not supported yet:** districts and cities as areas, routes or arrows between places, custom basemaps, video backgrounds. Say so plainly rather than approximating.
- Errors from mapcast are written to be fixed: read the message, correct the scene, retry.

## Troubleshooting

| Problem | Fix |
|---|---|
| `Chromium is missing` | `npx playwright install chromium` once |
| `Unknown country` | Try the official name or ISO 3-letter code (`"BGD"`) |
| Label unreadable / spills out | `labelSize: 0.7`, shorter label, or `label: false` |
| Render slow | Shorter duration, 720p (`width`/`height`), `camera: "static"` for stills |
| `npx` cannot find mapcast | Use the local checkout: `node ~/workspace/mapcast/bin/mapcast.js ...` |
