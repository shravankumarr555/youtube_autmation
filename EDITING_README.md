# YouTube Automation Agent & Video Editing Pipeline

This workspace combines the cloned [`youtube-automation-agent`](https://github.com/darkzOGx/youtube-automation-agent) repository with a local **WhisperX + FFmpeg + HeyGen Hyperframes** editing pipeline under `editing/` and reusable agent skills under `skills/`.

> **Windows PowerShell note:** If PowerShell's execution policy blocks `npm` (`npm.ps1`), run `npm.cmd` instead (e.g., `npm.cmd run demo`) or run `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` once.

---

## 1. Launch the Dashboard

### (a) Demo Mode (no API keys required)
Starts the dashboard with temporary sample data and publishing disabled:

```bash
npm run demo
```

Open **http://localhost:3456** in your browser. Press `Ctrl+C` to stop.

### (b) Setup Walkthrough & Live Mode
Configure your AI text/narration providers and optional YouTube OAuth credentials, then start the live dashboard:

```bash
npx playwright install chromium
npm run walkthrough
npm start
```

- `npm run walkthrough` guides you through provider and channel configuration (writes `.env` / local config without inventing keys).
- `npm start` launches the live production dashboard.

---

## 2. Editing Workspace Layout

All raw media, transcripts, edits, motion graphics, and final renders live in `editing/` so they stay separate from the cloned repository files:

| Folder | Purpose |
| :--- | :--- |
| `editing/input/` | Raw MP4 recordings, ElevenLabs voiceovers, and vehicle/product photos |
| `editing/transcripts/` | WhisperX word-level `<name>.json` and `<name>.txt` transcripts |
| `editing/edits/` | Approved cut lists (`<name>.cutlist.json`) and cleaned FFmpeg outputs |
| `editing/graphics/` | Hyperframes beat maps (`<name>.beatmap.json`), HTML/CSS overlays, and `.webm` alpha renders |
| `editing/output/` | Final 1080p MP4 renders normalized to `-14 LUFS` |

---

## 3. Three-Step Editing Workflow (WhisperX + FFmpeg + Hyperframes)

Reusable skill instructions live in:
- `skills/transcribe-video/SKILL.md`
- `skills/edit-video/SKILL.md`
- `skills/add-motion-graphics/SKILL.md`

### Step 1 — Transcribe (`skills/transcribe-video/SKILL.md`)
Place your raw video or voiceover in `editing/input/<name>.mp4` (or `.wav` / `.mp3`), then run WhisperX to generate exact word-level timestamps without modifying the source file:

```bash
# English (CPU)
whisperx "editing/input/<name>.mp4" --language en --model large-v3 --output_dir "editing/transcripts" --output_format all --compute_type int8 --device cpu

# Kannada (CPU)
whisperx "editing/input/<name>.mp4" --language kn --model large-v3 --output_dir "editing/transcripts" --output_format all --compute_type int8 --device cpu
```

Outputs: `editing/transcripts/<name>.json` and `editing/transcripts/<name>.txt`.

### Step 2 — Detect Dead Air, Fillers & Retakes (`skills/edit-video/SKILL.md`)
1. Inspect `editing/transcripts/<name>.json` for gaps `> 0.6s`, filler words, and retakes.
2. Review and approve the generated cut list (`editing/edits/<name>.cutlist.json`) before any video cut is executed.
3. Run FFmpeg with `80–120ms` safety padding around kept speech segments to prevent clipped words:

```bash
ffmpeg -y -i "editing/input/<name>.mp4" \
  -filter_complex "<approved_trim_and_concat_filter>" \
  -map "[outv]" -map "[outa]" \
  -c:v libx264 -preset medium -crf 18 -pix_fmt yuv420p \
  -c:a aac -b:a 192k \
  "editing/edits/<name>_clean.mp4"
```

### Step 3 — Motion Graphics, Word-Synced Captions & -14 LUFS Export (`skills/add-motion-graphics/SKILL.md`)
1. Build a JSON beat map (`editing/graphics/<name>.beatmap.json`) from the cleaned transcript pairing spoken words with titles, lower-thirds, spec cards, or photos from `editing/input/` (keeping all overlays out of the bottom `20%` caption safe zone, `y >= 864px` at `1920x1080`).
2. Render the Hyperframes / HTML overlay and composite to `1920x1080` at `-14 LUFS`:

```bash
npx hyperframes lint --dir "editing/graphics/<name>"
npx hyperframes render "editing/graphics/<name>" --output "editing/graphics/<name>_overlay.webm"

ffmpeg -y -i "editing/edits/<name>_clean.mp4" -i "editing/graphics/<name>_overlay.webm" \
  -filter_complex "[0:v]scale=1920:1080:force_original_aspect_ratio=decrease,pad=1920:1080:(ow-iw)/2:(oh-ih)/2,setsar=1[base];[1:v]scale=1920:1080[ov];[base][ov]overlay=0:0:shortest=1[outv];[0:a]loudnorm=I=-14:TP=-1.5:LRA=11[outa]" \
  -map "[outv]" -map "[outa]" \
  -c:v libx264 -preset medium -crf 18 -pix_fmt yuv420p \
  -c:a aac -b:a 192k -ar 48000 \
  "editing/output/<name>_final.mp4"
```
