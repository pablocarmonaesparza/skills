---
name: tiktok-edition
description: "End-to-end pipeline for producing 60-second TikTok videos from raw recordings. Triggers when the user says anything related to: creating a TikTok, editing a video, processing a new video, making a short-form video, running the video pipeline, or referencing Branding/raw-videos. Covers: transcription via AssemblyAI, content research via Perplexity, image search via APIFY, B-roll video download via Pexels, video editing in Remotion (layout modes, jump cuts, zooms, word-by-word subtitles, B-roll overlay), TikTok trend research, caption generation (AnswerThePublic + Perplexity trending), and Instagram Reels publishing via Graph API. Speaker language is Mexican Spanish."
---

# TikTok Video Production Pipeline

> **Language**: Speaker records in Mexican Spanish. All transcriptions, subtitles, and research account for this.

---

## Step 1 — Identify the New Video

A new video has been recorded and is ready for processing.

---

## Step 2 — Locate the Latest Video

### Source (Primary)

```
/Users/pablocarmona/Desktop/Projects/Branding/raw-videos
```

### Backup

```
https://drive.google.com/drive/u/1/folders/17hLVfIFJNqM1cRA9Z7aEK7cuaFFvTgu_
```

### Naming Convention

Files follow the pattern `{number}-{name}.mp4` (e.g., `2-remotion.mp4`, `3-mcp.mp4`).

### Agent Behavior

1. List all files in the local `raw-videos/` directory.
2. Identify the file with the **highest number prefix** — that is the latest video.
3. If the local file is missing or inaccessible, fall back to Google Drive (which has permissions).
4. Store the video number and name for use throughout the pipeline (e.g., `video_id = "2-remotion"`).

---

## Step 3 — Transcribe the Video

### Service

AssemblyAI

### API Key

```
126f5602aaac44fcb532de9f6c3772f4
```

### Requirements

- **Language**: Spanish (`es`)
- **Word-level timestamps**: Required (needed for the subtitle system in Step 7).
- **Input**: Use the local file from Step 2.

### Agent Behavior

1. Upload the video file to AssemblyAI or provide a URL if using Drive backup.
2. Request transcription with `word_boost` and word-level timestamps enabled.
3. Store the raw transcription result including the `words` array with `start` and `end` timestamps per word.

---

## Step 4 — Research, Correct & Structure

### Purpose

Take the raw transcription from Step 3, research the content for context, correct errors, and produce a structured JSON file that feeds all downstream steps (image search, video search, subtitles, editing).

### Tools

- **Claude**: For reasoning about the content, correcting the transcription, and structuring the output.
- **Perplexity MCP**: For researching proper nouns, events, companies, and news referenced in the video.

### Agent Behavior

1. Read the raw transcription.
2. Research the content:
   - Identify all proper nouns (people, companies, products, events, news).
   - If the main subject of the video is unclear, use contextual clues to research it.
   - Understand the **storytelling arc** — what is being discussed at each point in the video.
3. Correct the transcription:
   - Fix misheard words (especially proper nouns — e.g., "remosion" → "Remotion").
   - Fix grammatical errors in the transcription.
   - Preserve the original word-level timestamps from AssemblyAI.
4. Generate search keywords for downstream steps:
   - `search_keywords_images`: **Specific** — proper nouns, company names, logos, events, product names. These drive Google Image search (Step 5).
   - `search_keywords_video`: **Generic** — actions, scenes, moods, abstract visual concepts. These drive Pexels video search (Step 6). Pexels is a stock video library — searching for brand names or specific products returns nothing. The agent must "translate" the narrative into visual scenes (e.g., speaker says "Remotion lets you build videos with React" → Pexels query is "developer typing code laptop" or "programming screen").
     - **NEVER use queries like "TV commercial watching screen"** — these return literal TV screens with green static and children watching TV, which are irrelevant and cause visual glitches. Always focus on the SUBJECT MATTER, not the medium (TV, screen, commercial, advertisement).

### Output

A single JSON file saved to the video's asset folder. Structure:

```json
{
  "video_id": "2-remotion",
  "language": "es-MX",
  "duration_seconds": 63,
  "words": [
    {
      "word": "Hoy",
      "start_ms": 240,
      "end_ms": 480,
      "corrected": false
    },
    {
      "word": "Remotion",
      "start_ms": 510,
      "end_ms": 920,
      "corrected": true,
      "original": "remosion"
    }
  ],
  "segments": [
    {
      "start_ms": 0,
      "end_ms": 8000,
      "topic": "Intro — what is Remotion",
      "proper_nouns": ["Remotion", "React"],
      "search_keywords_images": ["Remotion logo", "React framework"],
      "search_keywords_video": ["coding", "programming screen"],
      "mood": "energetic"
    }
  ]
}
```

- The `words` array drives subtitles in Step 7.
- The `segments` array drives B-Roll search in Steps 5 and 6, and editorial decisions in Step 7.

---

## Step 4.5 — Create Asset Folder Structure

Before downloading any assets, create the folder structure:

```
/Users/pablocarmona/Desktop/Projects/Branding/assets/{number}-{name}/
├── imagenes/
├── videos/
└── transcription.json   ← the JSON output from Step 4
```

Example for video `2-remotion`:

```
/Users/pablocarmona/Desktop/Projects/Branding/assets/2-remotion/
├── imagenes/
├── videos/
└── transcription.json
```

---

## Step 5 — Download Images via APIFY

### Service

APIFY — Google Image Search actor

### API Key

```
$APIFY_API_TOKEN
```

### Actor

Google Image Search — ID: `A0mbiJG03dUk4EZ7S`

### Quantity

**1 image per 5 seconds of video** (e.g., ~12 images for a 60-second video).

### Query Quality Rules

Every `bRollQuery` MUST contain at least **one proper noun** (brand, product, person, publication, platform). If a query has zero proper nouns, it is too generic and will return useless stock imagery.

| BAD queries (no proper nouns) | GOOD queries (specific) |
|-------------------------------|------------------------|
| "money burning wasted budget" | "Procter Gamble advertising budget report" |
| "ROI graph growth chart" | "Google Ads ROI dashboard 2026" |
| "business competition race" | "Nike vs Adidas marketing war" |
| "trash can money wasted" | "The Information Silicon Valley publication logo" |
| "AI advertising future success" | "Meta Advantage+ AI ad platform interface" |

### Agent Behavior

1. **Before executing, read the actor's documentation** on Apify to confirm current input parameters and best practices.
2. For each segment in the Step 4 JSON, use `search_keywords_images` to build a query.
3. Run one API call per query (the actor processes one query per execution).
4. Append Google-style modifiers to bias toward horizontal, real photos: e.g., `"Remotion React framework" horizontal photo`.
5. **Filter results**:
   - **Horizontal only**: Validate downloaded image dimensions — width must be greater than height. Discard portrait images.
   - **No AI-generated images**: Prefer results from official sources (company websites, press outlets, news sites). Skip results from AI art platforms.
   - **Prefer official sources**: Company blogs, press rooms, news outlets, Wikipedia > random blogs or social media.
6. Download images to: `/Users/pablocarmona/Desktop/Projects/Branding/assets/{number}-{name}/imagenes/`
7. Name files descriptively: `01-remotion-logo.jpg`, `02-react-framework.jpg`, etc.
8. **Gemini Vision relevance check**: After downloading and re-encoding each image, validate it against the query and video title using `gemini-2.0-flash`. If IRRELEVANT, try up to 4 alternative candidates from the same search results. If all fail, skip the query entirely. This prevents llamas, random street photos, and unrelated stock imagery from appearing in videos.

---

## Step 6 — Download B-Roll Videos from Pexels

### Service

Pexels Video API

### API Key

```
gXDm7NmKIGhDLXRtIucZ8AOgO185mp0Gy2SO3eaoGZeTToafGHBjQxfm
```

### Endpoint

```
GET https://api.pexels.com/videos/search
Authorization: {API_KEY}
```

### Quantity

**Download two sets of videos:**
- **4 landscape videos** — for the 30% B-Roll zones (Modes A/B)
- **2-3 portrait videos** — for full-screen B-Roll (Mode D)

Total: ~6-7 videos for a 60-second video.

### Important: Pexels Search Style

Pexels is a stock video library. Its search works with **generic keywords, actions, and moods** — NOT specific names, brands, products, or news.

| Good Pexels Queries | Bad Pexels Queries |
|---------------------|--------------------|
| "programming code screen" | "Remotion" |
| "tech conference speaker stage" | "Jensen Huang NVIDIA" |
| "person scrolling phone" | "TikTok app interface" |
| "office team meeting" | "Anthropic Claude AI" |
| "sunset city skyline" | "Mexico City Reforma" |

The agent must translate narrative content into visual/action-based queries using `search_keywords_video` from the Step 4 JSON.

### Two Searches Per Segment: Landscape AND Portrait

**For each segment, run TWO searches with different orientations:**

#### Search 1: Landscape (for 30% zones)

| Parameter | Value |
|-----------|-------|
| `query` | From `search_keywords_video` |
| `orientation` | `landscape` |
| `min_duration` | `5` |
| `max_duration` | `15` |
| `per_page` | `3` |

#### Search 2: Portrait (for full-screen Mode D)

| Parameter | Value |
|-----------|-------|
| `query` | From `search_keywords_video` |
| `orientation` | `portrait` |
| `min_duration` | `5` |
| `max_duration` | `15` |
| `per_page` | `3` |

### Agent Behavior

1. **Before executing, read the Pexels API documentation** to confirm current parameters.
2. For each relevant segment, run **TWO searches** — one landscape, one portrait.
3. From results, select the best match based on narrative relevance.
4. Download from the `video_files` array — select `medium` or `large` quality (HD resolution without excessive file size).
5. **Trim each video to exactly 5 seconds** using ffmpeg or similar.
6. Save to: `/Users/pablocarmona/Desktop/Projects/Branding/assets/{number}-{name}/videos/`
7. **Name files with orientation prefix**: 
   - Landscape: `01-landscape-coding-screen.mp4`
   - Portrait: `01-portrait-coding-screen.mp4`

### When to Use Each Orientation

| Layout Mode | B-Roll Zone | Allowed Content |
|-------------|-------------|-----------------|
| Mode A | Bottom 30% | **Images ONLY** (from Google Images via Apify) |
| Mode B | Top 30% | **Images ONLY** (from Google Images via Apify) |
| Mode C | No B-Roll | — |
| Mode D | Full screen (100%) | **Images + portrait videos** (IIIV pattern: ~75% images, ~25% videos) |

**STRICT RULES:**
- **Mode A/B (horizontal 30% zones):** ONLY images are rendered. Videos are automatically **substituted** with images (rotation through available images). These zones show specific, recognizable content (logos, dashboards, people, products) from Google Images.
- **Mode D (full-screen B-Roll):** Follows the IIIV pattern (~75% images, ~25% portrait videos). Images display full-screen with `objectFit: cover`. Landscape videos are substituted with portrait versions. The main video plays underneath at 35% opacity.
- **AutoEdit.tsx enforces these rules** via a `substitutions` map that pre-computes replacements. **NEVER use `return null`** for wrong asset types — that causes black screens. Always substitute.
- **Minimum portrait videos needed:** 8+ (add 10-12 `pexelsVideoQueries` to ensure enough are downloaded).
- **Max 2 consecutive videos:** If the IIIV pattern would produce 3+ videos in a row, the 3rd is forced to an image. This is a safety net only — normal IIIV already spaces videos apart.

**Hook Text Overlay: REMOVED.** No title overlay appears at the start of the video. The `HookTextOverlay` component exists in code but is not rendered.

---

## Step 6.5 — Generate TikTok Thumbnail

### Service

Gemini Nano Banana — `gemini-2.5-flash-image` (image editing model)

### API Key

Configured via `GEMINI_API_KEY` environment variable.

### Purpose

Generate a 9:16 vertical thumbnail image that serves as the **TikTok cover**. The thumbnail is appended as the **last 1 second (30 frames)** of the rendered video, so the creator can select it as the cover in TikTok's upload flow.

### How it works

The agent takes the **hook image** (first downloaded Google Image — index 0, which contains faces, logos, or products) and sends it to Gemini Nano Banana with a prompt that instructs the model to **edit/extend the image into a professional thumbnail**. This is image-to-image editing, NOT generation from scratch.

### Input

1. **Hook image** — `assets/{video}/imagenes/01-*.jpg` (the first image, always the most relevant — faces, logos, products)
2. **Title text** — derived from the video filename: `"26. Open Flow.mov"` → `"OPEN FLOW"` (max 5 words, uppercased)
3. **Topic context** — first 5 topics from `analysis.json`

### Output

`assets/{video}/thumbnail.png` — exactly **1080×1920 pixels** (ffmpeg post-processing guarantees this).

### Technical Specs

- **Dimensions**: 1080 × 1920 pixels (9:16 vertical)
- **Format**: PNG, max 10 MB
- **Model config**: `responseModalities: ["IMAGE"]`, `imageConfig: { aspectRatio: "9:16" }`
- **Post-processing**: ffmpeg `scale=1080:1920:force_original_aspect_ratio=increase,crop=1080:1920` to guarantee exact dimensions

### Thumbnail Design Rules (researched 2026)

These rules are based on research of top tech YouTubers (MKBHD, Linus Tech Tips, Fireship) and thumbnail CTR studies. The agent MUST encode these into the Gemini prompt.

#### Typography

- **Max words**: 3–5 words. NEVER more. The title should be instantly readable in under 1 second.
- **Font style**: Bold/heavy sans-serif — the prompt should request fonts like **Bebas Neue, Anton, Roboto Bold, or Montserrat Black**. NEVER thin, script, serif, or decorative fonts.
- **Text size**: The title text should occupy **at least 30–40% of the image width**. It must be readable even when the thumbnail is tiny (128×72px).
- **Text color**: **White (#FFFFFF)** or **bright yellow (#FACC15)** text with a **thick black outline/stroke (2–3px)**. This is non-negotiable — it ensures readability on ANY background.
- **Letter spacing**: Tight/condensed (like Anton or Bebas Neue). No wide spacing.
- **Text placement**: Upper third of the image, centered horizontally. NEVER at the very bottom (TikTok UI overlaps there).
- **ONLY the title**: No subtitles, taglines, descriptions, or extra text. ONE text element only.

#### Color Schemes (for tech/AI content)

The prompt must request one of these proven high-CTR palettes:

| Palette | Background | Text | Accent | When to use |
|---------|-----------|------|--------|-------------|
| **Bold Energy** | Dark gray #282828 or #1C2433 | White #FFFFFF or yellow #FACC15 | Red #FF0000 or orange #FF721A | Breaking news, dramatic reveals |
| **Corporate Tech** | Navy #0B3C5D or #081624 | White #FFFFFF or light blue #D9E8F5 | Teal #328CC1 | Reviews, analysis, explainers |
| **Vibrant Pop** | Black #050608 | Bright yellow #FACC15 | Purple #6366F1 or pink #EC4899 | Hype, launches, "mind-blowing" content |
| **Complementary** | Dark | White | Blue #2563EB + Orange #F97316 | VS/comparison content, debates |

- **High contrast is mandatory**: Text must visually pop against the background. Dark backgrounds with bright text, or vice versa.
- **Avoid**: Muddy mid-tones, muted pastels, low-saturation colors. These get lost in feeds.
- **Dominant 2-color rule**: The best thumbnails are dominated by exactly 2 complementary colors. Not more.

#### Composition

- **Rule of thirds**: Main subject on a grid intersection, NOT dead center.
- **70-80% image, 20-30% text**: The hook image should dominate. Text is secondary but bold.
- **Single focal point**: ONE subject. No clutter, no multiple objects competing for attention.
- **The hook image IS the focal point**: Keep it large, prominent, and recognizable. The AI should edit/extend AROUND the image, not replace it.
- **Negative space**: Leave breathing room around the text. Don't fill every pixel.
- **Safe zones**: No critical elements in the bottom 15% (TikTok UI overlay) or top 5% (status bar).

#### Psychological Click Triggers

- **Curiosity gap**: The thumbnail should hint at something exciting without revealing it fully.
- **Emotion**: Faces with expressions (shock, excitement) outperform faceless thumbnails by 2-3x.
- **Transformation**: Before/after or "this changed everything" visual cues.
- **Urgency**: Visual energy — glows, sparks, dramatic lighting suggest "something big is happening."
- **Familiarity**: Recognizable logos, products, or faces increase trust and clicks.

#### Common Mistakes to AVOID

- ❌ Using thin, decorative, or unreadable fonts
- ❌ Adding too much text (more than 5 words)
- ❌ Generating an image from scratch instead of editing the hook image
- ❌ Low contrast (text blending into background)
- ❌ Cluttered composition with multiple subjects
- ❌ Adding text at the bottom (covered by TikTok UI)
- ❌ Using a landscape/horizontal image
- ❌ Generic AI art that doesn't relate to the specific video topic
- ❌ Adding extra text the prompt didn't ask for (taglines, descriptions)

### Gemini Prompt Template

The agent should construct the prompt following this structure:

```
Edit this image into a professional TikTok/YouTube tech thumbnail.

KEEP the main subject from this image — it should remain large, prominent, and recognizable.
EXTEND the image to fill a 9:16 vertical portrait format.

Add the text "[TITLE]" in bold [Bebas Neue/Anton]-style font:
- Positioned in the upper third, centered
- Very large (fills 30-40% of image width)
- White text with thick black outline
- Must be readable even at tiny sizes

Background: [dark navy/dark gray] with [describe color accent based on topic].
Add dramatic lighting: subtle glows, light leaks, or energy effects around the subject.
Style: Professional tech thumbnail like MKBHD or Fireship — high contrast, clean, 2 dominant colors.

ONLY include the text "[TITLE]". No other text, taglines, watermarks, or descriptions.
```

### Integration with Remotion

- The thumbnail is staged into Remotion's `publicDir` alongside other media files
- `thumbnailPath` is passed as a prop to the `AutoEdit` composition
- `Video.tsx` extends `durationInFrames` by **+30 frames (1 second)** when `thumbnailPath` exists
- `AutoEdit.tsx` renders the thumbnail as a **fullscreen `<Img>` overlay** (zIndex 100) on the last 30 frames
- The original video plays in FULL — the thumbnail is ADDED after the video ends, not replacing any frames
- If Gemini API fails or no API key is configured, the pipeline continues without a thumbnail (non-fatal)

### Pipeline Position

Runs as **Step 4c** in the `continue` command:

```
Step 4a: Download images (Apify/Google Images)
Step 4b: Download videos (Pexels)
Step 4c: Generate thumbnail (Gemini Nano Banana)  ← THIS STEP
Interleave assets (IIIV pattern)
Step 7: Edit in Remotion (thumbnail shown as last 1s)
```

### Caching

If `thumbnail.png` already exists in the assets directory, the step skips regeneration (idempotent). Delete it to force regeneration.

---

## Step 7 — Edit in Remotion

This is the most important step. The agent builds a Remotion composition that combines the main video, B-Roll assets, and subtitles into the final TikTok video.

**Before starting, the agent must read Remotion's documentation** — especially on `Video`, `Img`, `AbsoluteFill`, `Series`, `useCurrentFrame`, `interpolate`, `Easing`, `staticFile`, and the rendering pipeline.

---

### 7.1 Canvas

- Resolution: **1080 × 1920** (9:16 vertical)
- Frame rate: **30 fps**
- Duration: **59–61 seconds** (~1770–1830 frames)
- Codec: H.264, pixel format yuv420p
- Audio: AAC, 192kbps

---

### 7.2 Layout System

The video supports **four layout modes** that can switch mid-video based on narrative needs.

#### Mode A — Split: Main Top

| Zone | Vertical Position | Height |
|------|-------------------|--------|
| Main video | Top 70% | 1344px (y: 0–1344) |
| B-Roll | Bottom 30% | 576px (y: 1344–1920) |
| Subtitles | Bottom 30% of main video zone | ~403px band (y: 941–1344) |

#### Mode B — Split: Main Bottom

| Zone | Vertical Position | Height |
|------|-------------------|--------|
| B-Roll | Top 30% | 576px (y: 0–576) |
| Main video | Bottom 70% | 1344px (y: 576–1920) |
| Subtitles | Bottom 30% of main video zone | ~403px band (y: 1517–1920) |

#### Mode C — Full Main

| Zone | Vertical Position | Height |
|------|-------------------|--------|
| Main video | 100% | 1920px |
| B-Roll | None | — |
| Subtitles | Bottom 30% of main video (= bottom 30% of screen) | 576px (y: 1344–1920) |

#### Mode D — Full B-Roll Video

| Zone | Vertical Position | Height |
|------|-------------------|--------|
| B-Roll video | 100% (foreground) | 1920px |
| Main video | 100% (underneath, reduced opacity) | 1920px |
| Subtitles | Bottom 30% of B-Roll video (= bottom 30% of screen) | 576px (y: 1344–1920) |

#### Layout Rules

- **Mode switching**: Modes can change at any point during the video. Transition between modes is a clean instant cut (no animation or dissolve).
- **Zone separator**: None. Clean hard cut between zones.
- **Main video display**: Always centered horizontally, scaled to fill the zone width without stretching. Use crop (object-fit: cover, centered) — never distort aspect ratio.
- **B-Roll video**: Can appear in the 30% zone (Modes A/B) or full screen (Mode D). Landscape videos are auto-substituted with portrait versions in Mode D.
- **B-Roll images**: Can appear in the 30% zone (Modes A/B) **and** full screen (Mode D). Images display with `objectFit: cover` and look great at any size.
- **Mode D opacity**: When B-Roll occupies 100%, the main video stays underneath at **30–40% opacity**.

#### Code Pattern: Layout Modes

```tsx
const CANVAS = { width: 1080, height: 1920 };
const MAIN_RATIO = 0.7;
const BROLL_RATIO = 0.3;
const MAIN_HEIGHT = Math.round(CANVAS.height * MAIN_RATIO); // 1344
const BROLL_HEIGHT = Math.round(CANVAS.height * BROLL_RATIO); // 576

type LayoutMode = 'A' | 'B' | 'C' | 'D';

// Determine zones based on current mode
function getLayout(mode: LayoutMode) {
  switch (mode) {
    case 'A': // Main top, B-Roll bottom
      return {
        main: { top: 0, height: MAIN_HEIGHT },
        broll: { top: MAIN_HEIGHT, height: BROLL_HEIGHT },
        subtitleZone: { top: MAIN_HEIGHT - Math.round(MAIN_HEIGHT * 0.3), height: Math.round(MAIN_HEIGHT * 0.3) },
      };
    case 'B': // B-Roll top, Main bottom
      return {
        broll: { top: 0, height: BROLL_HEIGHT },
        main: { top: BROLL_HEIGHT, height: MAIN_HEIGHT },
        subtitleZone: { top: CANVAS.height - Math.round(MAIN_HEIGHT * 0.3), height: Math.round(MAIN_HEIGHT * 0.3) },
      };
    case 'C': // Full main, no B-Roll
      return {
        main: { top: 0, height: CANVAS.height },
        broll: null,
        subtitleZone: { top: Math.round(CANVAS.height * 0.7), height: Math.round(CANVAS.height * 0.3) },
      };
    case 'D': // Full B-Roll foreground, main underneath at reduced opacity
      return {
        main: { top: 0, height: CANVAS.height, opacity: 0.35 },
        broll: { top: 0, height: CANVAS.height },
        subtitleZone: { top: Math.round(CANVAS.height * 0.7), height: Math.round(CANVAS.height * 0.3) },
      };
  }
}
```

---

### 7.3 B-Roll Rules

#### Asset Types & Placement

| Asset Type | 30% Zone (Modes A/B) | Full Screen (Mode D) |
|------------|----------------------|----------------------|
| Image | ✅ (primary content) | ✅ (objectFit cover) |
| Video (portrait) | ❌ (auto-substituted with image) | ✅ |
| Video (landscape) | ❌ (auto-substituted with image) | ❌ (auto-substituted with portrait) |

#### Video Orientation Rules

- **Modes A/B (30% zones)**: ONLY images rendered. Any videos in the IIIV pattern are auto-substituted with images from the available pool. The 30% zones show specific, recognizable content (logos, dashboards, people, products).
- **Mode D (full screen)**: Images display full-screen with `objectFit: cover`. Portrait videos fill the canvas natively. Landscape videos are auto-substituted with portrait versions.
- File naming convention from Step 6: `01-landscape-*.mp4`, `01-portrait-*.mp4` for full screen.

#### Timing & Transitions

- B-Roll assets **swap every 5 seconds** (~150 frames).
- Images and videos **never appear simultaneously** — only one asset at a time.
- **Transition between B-Roll assets**: Hard cut ALWAYS — no fades, no crossfades.
- **Images (30% zones only)**: Display with crop-to-fill (no black bars). Apply a subtle Ken Burns effect — slow zoom from 100% to 105%. In Mode D (fullscreen), images render static (no Ken Burns) for clean fullscreen presentation.
- **Videos**: Play at native speed, crop-to-fill, already trimmed to 5 seconds.
- **Pattern**: Content-driven. The agent selects whichever asset (image or video) best matches what the speaker is discussing at that moment. No strict alternation required.

#### ⚠️ No Repeated Assets

- **Each image or video asset must appear AT MOST ONCE in the entire video.** Never reuse the same file in multiple B-Roll segments.
- When generating b_roll edit decisions in `analysis.json`, each `params.index` value must be unique — no two b_roll decisions may point to the same asset index.
- If the timeline has more segments than available assets, **download more assets** (go back to Steps 5/6) rather than repeating existing ones.
- If a gap-filling algorithm is used in the rendering code, it must **skip assets that were already used** by explicit b_roll decisions. Never cycle through the full asset list blindly.
- **Total b_roll decisions should equal the number of available assets.** Plan for 1 asset per 3-second window. For a 60s video → 20 assets minimum, for a 90s video → 30 assets minimum.

#### ⚠️ Image/Video B-Roll Distribution — 3:1 Image-to-Video Ratio (IIIV Pattern)

- **B-roll uses 12-second blocks**: 3 images × 3s each (9s) + 1 video × 3s (3s). Images dominate for visual context; videos provide motion breaks.
- **Target ratio: ~70% images / ~30% video** (3 images for every 1 video). This ratio must hold across ALL modes including Mode D. Images from Google provide high-recognition faces, logos, and products that are directly relevant to what the speaker is saying.
- **The pipeline interleaves assets automatically** in `index.ts` using an **IIIV (image, image, image, video)** pattern. When writing `analysis.json`, assign `params.index` values sequentially (0,1,2,3,4,5...). The pipeline will **remap** these to 1:1 positions in the interleaved array.
- **Video deduplication:** Portrait videos are preferred in IIIV slots. Landscape videos are appended separately so they're available for Remotion's substitution pools but don't occupy IIIV slots.
- **Use index 0 (first image) for the hook segment** — it will be a Google Images result showing a recognizable face, logo, or product that grabs attention immediately.
- **Each b_roll decision lasts 3 seconds** (not 5). Plan for ~1 asset per 3s of video.
- **Mode D (full-screen b-roll) allows BOTH images and portrait videos.** Images display full-screen with `objectFit: cover`. Landscape videos are auto-substituted with portrait versions.
- **Images are auto-sorted chronologically** by `useAtMs` before interleaving. Write `bRollQueries` in chronological order matching the transcript timeline.

#### ⚠️ Narrative Sync — Assets Must Match the Exact Moment

- B-Roll must visually represent or relate to what the speaker is saying **at that exact moment** in the timeline.
- When the speaker mentions a person, company, or event → the corresponding image should be on screen **at that moment**, not 5-10 seconds earlier.
- When the content is abstract or conceptual → use a Pexels video that matches the mood/action.
- **The `useAtMs` field in `assets.json` is the source of truth for when each asset should appear.** When building b_roll edit decisions in `analysis.json`, the `startMs` of each b_roll decision must align with the `useAtMs` of the asset it references. Do not assign assets sequentially by index — assign them by matching their intended timecode to the narrative moment.
- **Verification step**: Before finalizing `analysis.json`, cross-check every b_roll decision: "Is the image/video about what the speaker is saying between `startMs` and `endMs`?" If not, reassign the asset to the correct timeline position.
- **Common mistake to avoid**: Do not map assets sequentially (asset 0 → first b_roll slot, asset 1 → second slot, etc.). Instead, map by content relevance — the "Sam Altman" image goes where the speaker talks about Sam Altman, not in the first available slot.

#### Code Pattern: B-Roll Layer

```tsx
// BRollLayer receives layoutSegments to skip Mode C ranges during gap-filling.
// Substitution is done INLINE during segment building (no separate substitutions map).
// CRITICAL: Videos MUST be wrapped in <Sequence> so OffthreadVideo plays from frame 0.
// Ken Burns zoom applied ONLY in 30% zones (Mode A/B), NOT in fullscreen Mode D.
// Transitions: hard cuts ALWAYS — no fades, no crossfades (CROSSFADE_FRAMES = 0).

// Key architecture:
// 1. Build explicit segments from b_roll editDecisions
// 2. Fill gaps (skip Mode C ranges, use unused assets first)
// 3. Apply substitutions inline: Mode D landscape→portrait, Mode A/B video→image
// 4. pickUnused() prevents reusing paths already placed by other segments

{seg.type === "image" ? (
  <Img src={seg.src} style={{ objectFit: "cover", transform: kenBurns !== 1 ? `scale(${kenBurns})` : undefined }} />
) : (
  <Sequence from={seg.startFrame} durationInFrames={seg.durationFrames} layout="none">
    <OffthreadVideo src={seg.src} style={{ objectFit: "cover" }} muted />
  </Sequence>
)}
```

---

### 7.4 Jump Cuts

#### Timing

- **Frequency**: Approximately every **4 seconds** (~120 frames).
- **Total for 60s video**: 12–15 cuts.
- **Placement**: Align cuts with speech rhythm — cut at sentence boundaries, topic shifts, or emphasis changes. Never cut mid-word.

#### Execution

- A jump cut trims **3–8 frames** of dead air, pauses, or filler from the source video, creating a visible skip in the talking head.
- Ensure audio remains smooth across the cut — no audible pop or abrupt silence. Micro-crossfade 2–3 frames of audio at the seam if needed.
- Jump cuts only apply to the **main video** layer. B-Roll follows its own rhythm independently.

#### Pacing Variation

- **Seconds 0–3 (Hook)**: First cut within the first 3 seconds.
- **Seconds 3–45 (Core)**: Steady rhythm, one cut every ~4 seconds.
- **Seconds 45–60 (Climax/CTA)**: Accelerate slightly to one cut every ~3 seconds.

#### Code Pattern: Jump Cuts

```tsx
interface JumpCut {
  sourceStartFrame: number; // Where to start reading source video
  durationFrames: number;   // How many frames to show before next cut
}

const TalkingHeadLayer: React.FC<{ src: string; cuts: JumpCut[]; zoomEvents: ZoomEvent[] }> = ({ src, cuts, zoomEvents }) => {
  const frame = useCurrentFrame();

  // Find which cut segment we're in
  let accumulatedFrames = 0;
  let sourceFrame = 0;
  for (const cut of cuts) {
    if (frame < accumulatedFrames + cut.durationFrames) {
      sourceFrame = cut.sourceStartFrame + (frame - accumulatedFrames);
      break;
    }
    accumulatedFrames += cut.durationFrames;
  }

  // Apply zoom (see 7.5)
  const { scale, origin } = applyZoom(frame, zoomEvents);

  return (
    <div style={{ width: '100%', height: '100%', overflow: 'hidden' }}>
      <div style={{ transform: `scale(${scale})`, transformOrigin: origin, width: '100%', height: '100%' }}>
        <Video
          src={staticFile(src)}
          startFrom={sourceFrame}
          style={{ width: '100%', height: '100%', objectFit: 'cover', objectPosition: 'center top' }}
        />
      </div>
    </div>
  );
};
```

---

### 7.5 Zoom Effects

#### CRITICAL ZOOM RULES

1. **ONLY ZOOM IN.** Scale must ALWAYS increase (1.0 → 1.05, 1.05 → 1.10, etc.). NEVER decrease scale. NEVER zoom out. NEVER reset to 1.0 after zooming in.
2. **Zooms are CUMULATIVE.** Each zoom adds to the previous scale. If you're at 1.05 and zoom again, go to 1.10, NOT back to 1.0.
3. **DO NOT reset scale between zooms.** The video should progressively zoom in over time.

#### Timing (Content-Driven)

- Zoom when the speaker makes an important point, emphasis, or topic shift.
- **Typical range**: 4–8 zooms for a 60s video.
- **Never zoom and jump cut on the same frame.** Space by at least 15 frames.

#### Technical Specs

- **Scale increment per zoom**: 3–5% (e.g., 1.0 → 1.04 → 1.08 → 1.12)
- **Maximum final scale**: 1.25 (don't zoom beyond this)
- **Duration per zoom**: 15–30 frames (0.5–1 second)
- **Easing**: `Easing.out(Easing.ease)` — always ease-out
- **Transform origin**: `center 40%` (speaker's face area)

#### Code Pattern: Cumulative Zoom (ONLY ZOOM IN)

```tsx
// Define zoom keyframes as cumulative scale targets
const ZOOM_KEYFRAMES = [
  { frame: 0, scale: 1.0 },      // Start
  { frame: 90, scale: 1.04 },    // First zoom-in
  { frame: 250, scale: 1.08 },   // Second zoom-in
  { frame: 500, scale: 1.12 },   // Third zoom-in
  { frame: 900, scale: 1.16 },   // Fourth zoom-in
  // NEVER go back down - scale only increases
];

const MainVideo: React.FC = () => {
  const frame = useCurrentFrame();
  
  // Find which keyframe segment we're in
  let scale = 1.0;
  for (let i = 0; i < ZOOM_KEYFRAMES.length - 1; i++) {
    const current = ZOOM_KEYFRAMES[i];
    const next = ZOOM_KEYFRAMES[i + 1];
    
    if (frame >= current.frame && frame <= next.frame) {
      scale = interpolate(
        frame,
        [current.frame, next.frame],
        [current.scale, next.scale],
        { 
          extrapolateLeft: 'clamp', 
          extrapolateRight: 'clamp',
          easing: Easing.out(Easing.ease)
        }
      );
      break;
    } else if (frame > next.frame) {
      scale = next.scale; // Hold at this scale until next zoom
    }
  }
  
  return (
    <div style={{
      transform: `scale(${scale})`,
      transformOrigin: 'center 40%',
      width: '100%',
      height: '100%',
    }}>
      <Video src={staticFile('main.mp4')} style={{ width: '100%', height: '100%', objectFit: 'cover' }} />
    </div>
  );
};
```

**FORBIDDEN PATTERNS:**
```tsx
// ❌ NEVER DO THIS - zooming out
[1.0, 1.1, 1.0]  // Scale goes down - WRONG

// ❌ NEVER DO THIS - resetting between zooms  
if (frame > zoomEnd) scale = 1.0;  // Resets scale - WRONG

// ❌ NEVER DO THIS - alternating zoom in/out
{ frame: 100, scale: 1.1 }, { frame: 200, scale: 1.0 }  // Goes back down - WRONG
```

**CORRECT PATTERN:**
```tsx
// ✅ Scale only increases, never decreases
[1.0, 1.04, 1.08, 1.12, 1.16, 1.20]  // Always going up - CORRECT
```

---

### 7.6 Subtitles (MANDATORY)

**Subtitles are REQUIRED.** Every video MUST have word-by-word animated subtitles. Do not skip this step.

#### Use Remotion's Official Package

Use `@remotion/captions` with `createTikTokStyleCaptions()`. This is Remotion's official API for TikTok-style captions.

```bash
npm install @remotion/captions
```

#### Converting Transcription to Captions

The transcription from Step 4 must be converted to Remotion's `Caption` format:

```tsx
import { Caption, createTikTokStyleCaptions } from '@remotion/captions';

// Convert Step 4 JSON words array to Caption format
const captions: Caption[] = words.map((w, i) => ({
  text: i === 0 ? w.word : ` ${w.word}`, // Space before each word except first
  startMs: w.start_ms,
  endMs: w.end_ms,
  timestampMs: w.start_ms,
  confidence: null,
}));

// Create TikTok-style pages (word-by-word animation)
const { pages } = createTikTokStyleCaptions({
  captions,
  combineTokensWithinMilliseconds: 800, // Group very short words together
});
```

#### Subtitle Component (REQUIRED IMPLEMENTATION)

```tsx
import { useCurrentFrame, useVideoConfig } from 'remotion';
import { createTikTokStyleCaptions, Caption } from '@remotion/captions';

interface SubtitleProps {
  captions: Caption[];
}

export const Subtitles: React.FC<SubtitleProps> = ({ captions }) => {
  const frame = useCurrentFrame();
  const { fps } = useVideoConfig();
  const currentTimeMs = (frame / fps) * 1000;

  const { pages } = createTikTokStyleCaptions({
    captions,
    combineTokensWithinMilliseconds: 800,
  });

  // Find current page
  const currentPage = pages.find(
    (page) => currentTimeMs >= page.startMs && currentTimeMs < page.startMs + page.durationMs
  );

  if (!currentPage) return null;

  // Find current token within page
  const currentToken = currentPage.tokens.find(
    (token) => currentTimeMs >= token.fromMs && currentTimeMs < token.toMs
  );

  return (
    <div
      style={{
        position: 'absolute',
        bottom: '15%',
        left: 0,
        right: 0,
        display: 'flex',
        justifyContent: 'center',
        alignItems: 'center',
        padding: '0 40px',
      }}
    >
      <span
        style={{
          fontFamily: "'Montserrat', 'Inter', sans-serif",
          fontWeight: 900,
          fontSize: 72,
          textTransform: 'uppercase',
          color: '#FFFFFF',
          textShadow: `
            -3px -3px 0 #000,
            3px -3px 0 #000,
            -3px 3px 0 #000,
            3px 3px 0 #000,
            -4px 0 0 #000,
            4px 0 0 #000,
            0 -4px 0 #000,
            0 4px 0 #000
          `,
          whiteSpace: 'pre', // Preserve spaces from captions
        }}
      >
        {currentToken?.text.trim().toUpperCase() || currentPage.tokens[0]?.text.trim().toUpperCase()}
      </span>
    </div>
  );
};
```

#### Style Requirements

| Property | Value |
|----------|-------|
| Font family | `'Montserrat', 'Inter', sans-serif` |
| Font weight | 900 (Black) |
| Font size | 72px |
| Case | UPPERCASE |
| Color | White (#FFFFFF) |
| Outline | Thick black text-shadow (simulates stroke) |
| Background | None (transparent) |
| Position | Bottom 15% of screen, centered |

#### Animation Behavior

- **One word at a time**: Only the current word is visible.
- **Instant swap**: No fade, no scale, no slide — word A disappears, word B appears instantly.
- **Only visible during speech**: Subtitles disappear during pauses (when no token matches current time).
- **Whitespace preserved**: Use `white-space: pre` CSS property.

#### Integration in Main Composition

```tsx
export const TikTokVideo: React.FC<{ captions: Caption[] }> = ({ captions }) => {
  return (
    <AbsoluteFill>
      {/* Main video layer */}
      <MainVideoLayer />
      
      {/* B-Roll layer */}
      <BRollLayer />
      
      {/* Subtitles layer - ALWAYS ON TOP */}
      <Subtitles captions={captions} />
    </AbsoluteFill>
  );
};
```

**CRITICAL: The `<Subtitles>` component MUST be included in the composition. Do not omit it.**

---

### 7.7 The Hook — First 3 Seconds

This is the most critical window. The goal: prevent the scroll.

#### Rules

1. **Frame 1**: Something visually interesting must be on screen immediately. No black frames, no fade-ins, no logos.
2. **Audio starts at frame 0**: No silence. The speaker should already be talking.
3. **First 1.5 seconds**: Display a bold text overlay (3–5 words max) that creates curiosity. Examples: "Nobody talks about this...", "This changes everything", "Mistake #1 is..."
4. **First 3 seconds**: Include at least one pattern interrupt (a zoom, a cut, or a B-Roll swap).
5. **B-Roll**: Open with the strongest, most visually compelling B-Roll asset.

#### Hook Text Overlay — REMOVED

**The hook text overlay has been permanently removed.** The user never requested it and does not want any title/text overlay at the start of the video. The `HookTextOverlay` component in AutoEdit.tsx is no longer rendered. The `hookText` field in analysis.json is still generated (for metadata/thumbnail purposes) but is NOT displayed on the video.

---

### 7.8 Pacing Guidelines

These are **guidelines, not rigid rules**. Content drives the rhythm.

| Segment | Seconds | Guidance |
|---------|---------|----------|
| Hook | 0–3 | Maximum energy. At least one pattern interrupt (cut or zoom). Strongest B-Roll. |
| Setup | 3–15 | High energy. Establish rhythm with cuts. Zoom on key reveals. |
| Core Content | 15–45 | Steady pacing. Zoom on emphasis moments. B-Roll synced to narrative. |
| Climax | 45–52 | Accelerate slightly. Build toward conclusion. |
| CTA / Close | 52–60 | Maximum energy. Strong final zoom if there's a punchline or CTA. |

**Anti-pattern**: Don't zoom mechanically (every X seconds). Zoom when the speaker earns it with their delivery.

**Typical totals for 60s video** (varies by content):
- Jump cuts: 12–15
- Zooms: 6–12 (content-dependent)
- B-Roll swaps: ~11

---

### 7.9 Audio Rules

- **No music.** The video has speech audio only.
- **No silence at the start.** Audio begins at frame 0.
- **Jump cut audio**: Ensure no audible pop or gap at cut points. Micro-crossfade 2–3 frames if needed.
- **Volume**: Normalize speech audio to consistent level throughout.

---

### 7.10 What NOT to Do

**ZOOM VIOLATIONS (will break the video):**
- ❌ **NEVER zoom out** — scale must only increase, never decrease
- ❌ **NEVER reset scale to 1.0** after zooming in
- ❌ **NEVER alternate zoom in/out** — it's always cumulative zoom in
- ❌ **NEVER use output ranges like `[1.0, 1.1, 1.0]`** — that's a zoom out

**SUBTITLE VIOLATIONS (will break the video):**
- ❌ **NEVER omit subtitles** — they are mandatory
- ❌ **NEVER forget to include `<Subtitles>` component** in the composition
- ❌ **NEVER use subtitle backgrounds** — transparent only

**B-ROLL ORIENTATION VIOLATIONS (will look terrible):**
- ❌ **NEVER use landscape videos in Mode D (full screen)** — they cause black bars (auto-substituted with portrait)
- ❌ **NEVER render videos in Modes A/B (30% zones)** — they are auto-substituted with images. Only images appear in 30% zones.
- ✅ Images work in ALL modes including Mode D (objectFit cover)

**B-ROLL RATIO VIOLATIONS (will make the video too "stocky"):**
- ❌ **NEVER let videos exceed 30% of total b-roll time** — target 75% images / 25% videos
- ❌ **NEVER show 3+ consecutive video clips** — max 2 consecutive, then force an image break
- ❌ **NEVER cluster all images first and all videos last** — IIIV interleaving (image, image, image, video) must distribute both types across the entire timeline

**B-ROLL CONTENT VIOLATIONS (will make the video look amateurish):**
- ❌ **NEVER repeat the same asset** — each image/video must appear exactly once in the entire video
- ❌ **NEVER show an asset before the speaker talks about its subject** — if the image is "Sam Altman", it must appear when the speaker mentions Sam Altman, not 10 seconds earlier
- ❌ **NEVER write `bRollQueries` in random order** — they must be in chronological order matching the transcript timeline (pipeline sorts by `useAtMs` but correct order helps)
- ❌ **NEVER use a gap-filling algorithm that blindly cycles through assets** — gap fillers must exclude already-used assets
- ❌ **NEVER have fewer assets than timeline segments** — if the timeline needs 19 slots, download 19+ unique assets

**STAGING VIOLATIONS (will cause white/blank frames):**
- ❌ **NEVER fall back to absolute filesystem paths** in Remotion props — if staging fails, drop the asset instead of using the original path
- ❌ **NEVER assume all assets stage successfully** — 06-edit.ts filters out un-staged assets with a warning

**MODE C VIOLATIONS:**
- ❌ **NEVER gap-fill during Mode C time ranges** — Mode C = full main video, no b-roll zone exists. Gap-filling there wastes assets.

**OTHER VIOLATIONS:**
- ❌ No static frames longer than 4 seconds without a pattern interrupt (zoom, cut, or B-Roll swap)
- ❌ No simultaneous image + video in B-Roll zone
- ❌ No stretched or distorted video — always crop-to-fill, centered
- ❌ No zoom + jump cut on the same frame (space by at least 15 frames)
- ❌ No music or sound effects
- ❌ No fade-in at the start — content begins instantly

---

### 7.11 Pre-Render Checklist

**MANDATORY (video will fail without these):**
- [ ] **Subtitles component is included** in the composition
- [ ] **Subtitles use `@remotion/captions`** with `createTikTokStyleCaptions()`
- [ ] **All zooms are zoom-in only** — scale never decreases
- [ ] **Zoom scale is cumulative** — never resets to 1.0

**Quality checks:**
- [ ] First frame has visual content (not black, not blurry)
- [ ] Audio starts at frame 0 (no leading silence)
- [ ] Hook text overlay: REMOVED (not rendered)
- [ ] At least one pattern interrupt in the first 3 seconds
- [ ] Jump cuts total: 12–15
- [ ] No static segment exceeds 4 seconds without a pattern interrupt
- [ ] B-Roll is never empty in split modes (crossfade max 12 frames)
- [ ] **No repeated assets** — every `params.index` in b_roll decisions is unique
- [ ] **Asset-narrative alignment** — each b_roll decision's `startMs` matches the `useAtMs` of its referenced asset (±2 seconds tolerance)
- [ ] **Enough assets for full coverage** — total unique assets ≥ (video duration ÷ 5 seconds)
- [ ] **Image/video distribution** — IIIV pattern (3 images + 1 video per 12-second block). Mode A/B = images ONLY (videos auto-substituted). Mode D = images + portrait videos (~75%/25%). Every bRollQuery has at least one proper noun.
- [ ] B-Roll swaps are narratively synced to speech content
- [ ] All video layers use crop-to-fill — no stretching, no black bars
- [ ] Audio is smooth across all jump cuts (no pops or gaps)
- [ ] Layout mode switches are clean instant cuts
- [ ] Output: 1080×1920, 30fps, H.264, AAC 192kbps
- [ ] Duration: 59–61 seconds

### 7.12 Render Command

```bash
npx remotion render TikTok out/video.mp4 \
  --codec h264 \
  --crf 18 \
  --pixel-format yuv420p \
  --audio-codec aac \
  --audio-bitrate 192k
```

### 7.13 Retention Targets (Reference)

| Checkpoint | Target Retention | What the edit should do |
|------------|-----------------|------------------------|
| 3 seconds | ≥85% | Strong hook + instant visual + audio from frame 0 |
| 15 seconds | ≥60% | Steady pattern interrupts, narrative engagement |
| 30 seconds | ≥50% | Maintained pacing, content-driven B-Roll |
| 60 seconds | ≥35% | Accelerated ending, strong close |

---

## Step 8 — TikTok Trends Research

### Service

APIFY — TikTok Trends Scraper actor

### API Key

```
$APIFY_API_TOKEN
```

### Actor

TikTok Trends Scraper — ID: `sDvA9jM4WRTDX4Syr`

### Purpose

After the video is edited, research current TikTok trends to optimize the post's caption, hashtags, and discoverability.

### Agent Behavior

1. **Before executing, read the actor's documentation** on Apify to confirm current input parameters.
2. **First pass — General trends**:
   - Region: Latin America (Mexico + broader Spanish-speaking countries).
   - Scrape: trending hashtags, trending sounds, trending keywords.
   - `resultsPerPage`: 100
3. **Second pass — Topic-filtered trends**:
   - Use the proper nouns and topics from the Step 4 JSON to filter for trends relevant to the video's subject.
   - Cross-reference general trends with the video's content to find overlaps.
4. **Compile output**: A plain text summary containing:
   - **Recommended hashtags**: Mix of high-volume general trends + niche topic-specific tags.
   - **Trending sounds**: Any relevant trending audio that could be referenced in the caption or future videos.
   - **Keywords**: Terms currently trending that relate to the video's content.
5. Save to: `/Users/pablocarmona/Desktop/Projects/Branding/assets/{number}-{name}/tiktok-trends.txt`

---

## Pipeline Summary

| Step | Action | Input | Output |
|------|--------|-------|--------|
| 1 | New video exists | — | — |
| 2 | Find latest video | `raw-videos/` directory | Video file path + video_id |
| 3 | Transcribe | Video file → AssemblyAI | Raw transcription with word timestamps |
| 4 | Research + correct + structure | Raw transcription → Claude + Perplexity | `transcription.json` |
| 4.5 | Create asset folders | video_id | Folder structure ready |
| 5 | Download images | `search_keywords_images` → APIFY Google Images | `imagenes/` populated |
| 6 | Download B-Roll videos | `search_keywords_video` → Pexels API | `videos/` populated (trimmed to 5s) |
| 7 | Edit in Remotion | All assets + transcription.json | Final `video.mp4` (1080×1920, 30fps) |
| 8 | TikTok trends | APIFY TikTok Trends | `tiktok-trends.txt` |

### Final Asset Folder Structure

```
/Users/pablocarmona/Desktop/Projects/Branding/assets/{number}-{name}/
├── imagenes/
│   ├── 01-remotion-logo.jpg
│   ├── 02-react-framework.jpg
│   └── ...
├── videos/
│   ├── 01-coding-screen.mp4
│   ├── 02-conference-stage.mp4
│   └── ...
├── transcription.json
├── tiktok-trends.txt
└── out/
    └── video.mp4
```

---

## Critical Reminders for the Agent

1. **Always read documentation before executing each step.** APIs change. Confirm parameters are current.
2. **Pexels ≠ Google Images.** Pexels needs generic/action keywords. Google Images needs specific names/brands.
3. **The Step 4 JSON is the single source of truth** for all downstream steps. Word timestamps drive subtitles. Segments drive B-Roll selection. Search keywords drive asset downloads.
4. **Content drives editing decisions.** The pacing map, layout modes, and B-Roll selection are guidelines — the agent should adapt based on what the speaker is actually saying.
5. **No shortcuts on the hook.** The first 3 seconds determine whether the video reaches anyone. Every rule in section 7.7 is mandatory.
6. **⚠️ ZOOM-IN ONLY.** Scale must ALWAYS increase. NEVER decrease scale. NEVER reset to 1.0. NEVER zoom out. This is non-negotiable.
7. **⚠️ SUBTITLES ARE MANDATORY.** Every video MUST include the `<Subtitles>` component using `@remotion/captions`. Do not skip or omit subtitles under any circumstance.

---

## Appendix A — `/procesar-video` Command

# /procesar-video

Procesa un video a través del pipeline completo de producción.

## Argumentos

$ARGUMENTS puede ser:
- Una ruta local a un video (ej: `~/Desktop/video.mov`)
- Un file ID de Google Drive (ej: `1abc123def`)
- La palabra `check` para buscar videos nuevos en Drive
- Vacío para ver instrucciones

## Instrucciones

Sigue estos pasos secuencialmente:

### Paso 1: Identificar el video

Si `$ARGUMENTS` contiene `check` o está vacío:
```bash
cd ~/Desktop/Projects/Branding/video-pipeline && PATH="/opt/homebrew/bin:$PATH" npx tsx src/index.ts check
```
Muestra los videos encontrados y pregunta cuál procesar.

Si `$ARGUMENTS` es una ruta de archivo local:
```bash
cd ~/Desktop/Projects/Branding/video-pipeline && PATH="/opt/homebrew/bin:$PATH" npx tsx src/index.ts local "$ARGUMENTS"
```

Si `$ARGUMENTS` parece un file ID de Drive (string alfanumérico):
```bash
cd ~/Desktop/Projects/Branding/video-pipeline && PATH="/opt/homebrew/bin:$PATH" npx tsx src/index.ts full "$ARGUMENTS" "video.mp4"
```

### Paso 2: Esperar transcripción

El comando anterior descarga el video y lo transcribe con AssemblyAI. Cuando termine, imprime el `videoDir`. Guarda esa ruta.

### Paso 3: Analizar el contenido (TU TRABAJO)

Lee el archivo `analysis-context.json` del videoDir. Contiene:
- Metadata del video (duración, resolución, fps)
- Transcripción completa con timestamps por palabra
- Utterances por speaker

Analiza el contenido como editor de video profesional y escribe `analysis.json` en el mismo directorio. Sigue estas reglas:

1. Determina el tipo de contenido: educational, vlog, promo, o story
2. Identifica temas clave y momentos importantes
3. El HOOK (primeros 3 segundos) siempre lleva zoom_in
4. No más de 8 segundos sin un cambio visual
5. Sugiere B-roll queries para imágenes relevantes
6. Los timestamps DEBEN corresponder con los de la transcripción
7. Videos cortos (<30s): pocos efectos. Videos largos (>2min): dividir en secciones
8. Genera título y descripción para redes sociales
9. Incluye keywords para investigación en Exolyt

El JSON debe seguir la estructura exacta de VideoAnalysis (ver CLAUDE.md).

### Paso 4: Continuar el pipeline

```bash
cd ~/Desktop/Projects/Branding/video-pipeline && PATH="/opt/homebrew/bin:$PATH" npx tsx src/index.ts continue <videoDir>
```

Esto ejecuta:
- Extracción de imágenes B-roll (Apify)
- Generación de clips AI (Kling, si analysis lo indica)
- Edición con Remotion (subtítulos, zooms, transiciones, B-roll)
- Research de tendencias en Exolyt
- Upload a Google Drive + entrada en Notion

### Paso 5: Reportar resultados

Al terminar, muestra al usuario:
- Link al video editado en Drive
- Link a la entrada en Notion
- Resumen del análisis (tipo, temas, hashtags sugeridos)

---

## Appendix B — Caption Generation Process

After the video is rendered, generate a caption following these steps IN ORDER:

### Step 1: AnswerThePublic via Apify

Use actor `E0TlF7g98F9rRRAbE` (`deadlyaccurate/answer-the-public`). Search 3 keywords related to the video topic. Language: `es`, Region: `mx`. Extract top questions and search volume data.

### Step 2: Perplexity Trending Search

Search what's trending THIS WEEK related to the topic. Look for concrete news, stats, announcements — not generic trends.

### Step 3: Identify 3 Pain Points or Curiosidades

Cross-reference: video transcript data + AnswerThePublic search data + Perplexity trending data.

### Step 4: Select 1 of 3 Caption Styles BY BEST FIT

Choose whichever style the data supports best (not random):

- **Pregunta controversial (rage bait)** — when data reveals a common misconception or ironic behavior
- **Dato sorprendente (hook de curiosidad)** — when there's a shocking stat or contrast
- **Directa al beneficio (qué gana el usuario)** — when the value prop is clear and strong

### Step 5: Write the Caption

Rules:
- **First line**: MAX 150 chars, must NOT repeat any phrase from the video transcript
- **Body**: Add NEW value not in the video (AnswerThePublic data, Perplexity trending news, contrasting stats)
- **CTA**: Specific and visual ("Mándalo a tu compa que..." NOT "guarda esto")
- The caption COMPLEMENTS the video, never summarizes it

### Step 6: Hashtags

5-7 total. Mix:
- 2 alto volumen (>1M views)
- 3 nicho (<100K)
- 2 trending (from Perplexity/this week's news)

### Key Principle

Caption ≠ transcription. The caption adds context, new data, and provokes action. The viewer already watches the video — the caption extends the experience.

---

## Appendix C — Instagram Publishing Process

After caption is generated, publish to Instagram as a Reel:

### Step 1: Upload video + thumbnail to catbox.moe

Free hosting, up to 200MB, returns direct URLs:

```bash
curl -s -F "reqtype=fileupload" -F "fileToUpload=@file.mp4" https://catbox.moe/user/api.php
```

Returns direct URL like `https://files.catbox.moe/abc123.mp4`

### Step 2: Create Reel container via Instagram Graph API

```
POST https://graph.facebook.com/v21.0/{IG_USER_ID}/media
```

Params: `media_type=REELS`, `video_url`, `cover_url` (thumbnail), `caption`, `share_to_feed=true`, `access_token`

### Step 3: Poll for processing

```
GET /{container_id}?fields=status_code,status
```

Poll every 10 seconds until `FINISHED`.

### Step 4: Publish

```
POST https://graph.facebook.com/v21.0/{IG_USER_ID}/media_publish
```

With `creation_id` from Step 2.

### Account Details

- **Account**: @pblcrmn.ai
- **IG Business Account ID**: `17841480196053317`
- **Page ID**: `991207170744166`
- **Token**: Stored in `.env` as `INSTAGRAM_ACCESS_TOKEN` (Page token, not user token)

### Important Notes

- **GCS bucket** `claude-code-pipeline-media` exists but API key auth is blocked — use catbox.moe instead
- **Google Drive URLs DON'T work** with Instagram API (blocked since late 2024)
