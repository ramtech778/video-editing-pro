# Example: Animated Map Video (mapcast)

**Request:** "Globe theke Bangladesh e dive koro, flag style e, 9:16 Shorts er jonno — 1971 video tar hook hisebe."

## Scene file — `bangladesh-globe.json`

```json
{
  "aspect": "9:16",
  "duration": 7,
  "camera": "globe",
  "highlights": [
    { "country": "Bangladesh", "style": "flag", "label": "BANGLADESH", "capital": "Dhaka" }
  ]
}
```

## Commands

```bash
# 1. Preview one frame first (check the label + highlight)
npx mapcast render bangladesh-globe.json -o preview.png

# 2. Render the video
npx mapcast render bangladesh-globe.json -o bangladesh-globe.mp4
```

**Result:** 7-second vertical video — spinning Earth → dive → Bangladesh fills the frame with its flag over the terrain, "BANGLADESH" rising in, Dhaka marked. Use it as the 0–3 s hook, then hard-cut to the main footage.

## More examples

### Bangladesh flag highlight, push-in (5 s, 9:16)

```json
{
  "aspect": "9:16",
  "duration": 5,
  "camera": "push-in",
  "highlights": [
    { "country": "Bangladesh", "style": "flag", "label": "BANGLADESH\n1971" }
  ]
}
```

### 1971 history — old paper map, zoom-in

```json
{
  "aspect": "9:16",
  "duration": 6,
  "camera": "zoom-in",
  "basemap": "paper",
  "highlights": [
    { "country": "Bangladesh", "style": "outline", "label": "BANGLADESH", "labelFont": "serif" }
  ]
}
```

### Country tour — fly from Bangladesh to India to Pakistan

```json
{
  "aspect": "9:16",
  "camera": "fly",
  "highlights": [
    { "country": "Bangladesh", "color": "green" },
    { "country": "India", "color": "#c8102e" },
    { "country": "Pakistan", "color": "#01411c" }
  ]
}
```

### Data map — population (millions)

```json
{
  "aspect": "16:9",
  "data": {
    "title": "Population (millions)",
    "unit": "M",
    "scheme": "blues",
    "labels": "both",
    "values": { "India": 1441, "China": 1425, "Bangladesh": 173, "Pakistan": 240 }
  }
}
```

> Numbers above are examples — always use figures the user gave or that you can cite with source and year.

## Using it in a CapCut edit

1. Render the map clip in 9:16.
2. Import it as the first clip (hook, 0–3 s).
3. Add Bengali voiceover/text on top; if you add your own text, set `"label": false` in the scene.
4. Apply your project's color grade lightly so the cut feels seamless.

**Imagery credit (include where you publish):** the exact line mapcast prints after the render, e.g. "NASA Blue Marble (public domain, via NASA GIBS)".
