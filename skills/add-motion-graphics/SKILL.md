---
name: add-motion-graphics
description: Generate a JSON beat map from the cleaned transcript, render word-synced animated captions and HTML/CSS motion graphics (titles, lower-thirds, spec cards, product photos) with HeyGen Hyperframes outside the bottom 20% caption safe zone, and export a 1080p MP4 normalized to -14 LUFS in editing/output/.
---

# Add Motion Graphics Skill

Use this skill to pair cleaned narration/video in `editing/edits/` with timed motion graphics, product/vehicle photos from `editing/input/`, and word-synced animated captions, exporting a final broadcast-ready 1080p MP4 to `editing/output/`.

## Design & Layout Invariants
- **Caption safe zone (bottom 20%):** On a `1920x1080` canvas (`1080p`), the bottom `20%` (`y >= 864px`, i.e., bottom `216px`) is reserved exclusively for word-synced captions. **Never** place titles, lower-thirds, spec cards, or photo callouts inside `y >= 864px`.
- **Upper/side placement for overlays:** Position lower-thirds above `y = 864px` (e.g., `bottom: 240px`), and place spec cards, callouts, and vehicle/product photo overlays in the upper `80%` (`0 <= y <= 840px`).
- **Audio loudness standard:** Final output must be loudness-normalized to **`-14 LUFS`** integrated (`I=-14:TP=-1.5:LRA=11`) using FFmpeg `loudnorm`.
- **Target video format:** `1920x1080`, `yuv420p`, H.264 (`libx264`), AAC audio (`48kHz`, `192k+`).

## Workflow

1. **Gather inputs**
   - Cleaned video/audio: `editing/edits/<name>_clean.mp4` (or `.wav`)
   - Cleaned word-level transcript: `editing/edits/<name>_clean.transcript.json` (or `editing/transcripts/<name>.json` if uncut)
   - Visual assets (if any): photos/logos in `editing/input/` (e.g., vehicle or product photos)

2. **Generate JSON Beat Map (`editing/graphics/<name>.beatmap.json`)**
   Analyze the transcript word timestamps and build a structured beat map pairing spoken phrases/keywords with timed visual callouts:
   ```json
   {
     "video": "editing/edits/<name>_clean.mp4",
     "resolution": { "width": 1920, "height": 1080, "fps": 30 },
     "captionSafeZone": { "bottomPercent": 20, "minCaptionY": 864 },
     "beats": [
       {
         "id": "beat-1",
         "type": "title",
         "start": 0.2,
         "end": 3.5,
         "triggerWord": "...",
         "position": "center-upper",
         "text": "Headline Text",
         "subtext": "Subtitle"
       },
       {
         "id": "beat-2",
         "type": "spec-card",
         "start": 12.4,
         "end": 17.0,
         "triggerWord": "...",
         "position": "top-right",
         "items": [{ "label": "Power", "value": "320 HP" }]
       },
       {
         "id": "beat-3",
         "type": "photo-callout",
         "start": 24.0,
         "end": 29.5,
         "asset": "editing/input/product.jpg",
         "position": "left-upper",
         "caption": "Real-world unit"
       }
     ],
     "captions": [
       { "word": "Example", "start": 0.20, "end": 0.52 }
     ]
   }
   ```
   Supported callout types: `title`, `lower-third` (placed above `y = 864px`), `spec-card`, `photo-callout`.

3. **Build HeyGen Hyperframes / HTML Overlay Composition (`editing/graphics/<name>/`)**
   Create a self-contained HTML/CSS/JS composition in `editing/graphics/<name>/index.html` driven by `editing/graphics/<name>.beatmap.json`:
   - Render word-synced animated captions (active word highlight) locked inside the bottom `20%` safe zone (`bottom: 48px`, `max-height: 168px`).
   - Render animated titles, lower-thirds, spec cards, and photo overlays strictly within the top `80%` (`height: 864px` safe container).
   - Use transparent background (`background: transparent`) when exporting an overlay track, or embed the video if rendering the full frame.
   - Render the Hyperframes composition via `npx hyperframes` (or headless Playwright/Chromium frame capture if Hyperframes CLI is not yet initialized):
     ```bash
     npx hyperframes lint --dir "editing/graphics/<name>"
     npx hyperframes render "editing/graphics/<name>" --output "editing/graphics/<name>_overlay.webm"
     ```
     *(If rendering a transparent `.webm` VP9 alpha overlay, composite it onto the cleaned video with FFmpeg; if Hyperframes renders the full composite directly, proceed to loudness normalization.)*

4. **Composite & Export 1080p MP4 at -14 LUFS (`editing/output/<name>_final.mp4`)**
   Composite the transparent overlay (if rendered separately) onto `editing/edits/<name>_clean.mp4`, scale/pad to `1920x1080`, and normalize audio to `-14 LUFS` using a two-pass or single-pass `loudnorm` filter:

   ```bash
   ffmpeg -y -i "editing/edits/<name>_clean.mp4" -i "editing/graphics/<name>_overlay.webm" \
     -filter_complex "[0:v]scale=1920:1080:force_original_aspect_ratio=decrease,pad=1920:1080:(ow-iw)/2:(oh-ih)/2,setsar=1[base];[1:v]scale=1920:1080[ov];[base][ov]overlay=0:0:shortest=1[outv];[0:a]loudnorm=I=-14:TP=-1.5:LRA=11[outa]" \
     -map "[outv]" -map "[outa]" \
     -c:v libx264 -preset medium -crf 18 -pix_fmt yuv420p \
     -c:a aac -b:a 192k -ar 48000 \
     "editing/output/<name>_final.mp4"
   ```

5. **Verify Final Output**
   - Confirm `editing/output/<name>_final.mp4` exists.
   - Verify `1920x1080` dimensions with `ffprobe`.
   - Verify integrated loudness is approximately `-14.0 LUFS` using `ffmpeg -i "editing/output/<name>_final.mp4" -af loudnorm=I=-14:TP=-1.5:LRA=11:print_format=summary -f null -`.
