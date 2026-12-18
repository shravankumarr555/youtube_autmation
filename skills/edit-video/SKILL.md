---
name: edit-video
description: Analyze word-level transcripts in editing/transcripts/ to detect dead air (>0.6s), filler words, and retakes; present a cut list for user approval before executing non-destructive FFmpeg trims with 80-120ms safety padding into editing/edits/.
---

# Edit Video Skill

Use this skill to remove dead air, filler words, and retakes from raw media in `editing/input/` using word-level timestamps from `editing/transcripts/<name>.json`.

## Rules
- **Human approval gate:** Always generate and display the proposed cut list (timestamps, durations, reason, and transcript context) and **wait for explicit user approval** before running FFmpeg edits.
- **Safety padding:** Apply `80–120ms` (`0.08s–0.12s`, default `0.10s`) padding around kept speech boundaries so word onsets and trailing consonants are never clipped.
- **Non-destructive:** Never overwrite `editing/input/<filename>`. Write all cut lists and edited media into `editing/edits/`.

## Workflow

1. **Load transcript & media metadata**
   - Read `editing/transcripts/<name>.json` and locate the matching source file in `editing/input/`.
   - Probe the source media with `ffprobe` to verify stream codecs, resolution, frame rate (`fps`), and sample rate.

2. **Detect candidate cuts**
   Scan word-level `start` / `end` timestamps across segments:
   - **Dead air / pauses:** Gaps between consecutive words (or before the first / after the last word) strictly longer than `0.6s` (`gap > 0.60`).
   - **Filler words:** Standalone hesitations such as `um`, `uh`, `ah`, `er`, `hmm`, `like` (when isolated by pauses), `you know`, or user-specified fillers.
   - **Retakes / false starts:** Repeated phrases or incomplete clauses immediately followed by a restarted phrase (e.g., identical leading 2+ words within a short window).

3. **Build keep-segments with 80–120ms padding**
   - Default padding: `100ms` (`0.10s`) before speech start and `100ms` (`0.10s`) after speech end (clamped to `[0, media_duration]`).
   - Merge any adjacent keep-segments whose padded boundaries overlap or come within `50ms`.
   - Save the proposed plan to `editing/edits/<name>.cutlist.json` with `cuts` (removed ranges + reason) and `keep` (padded `[start, end]` intervals).

4. **Present cut list for approval (STOP HERE until approved)**
   Print a concise table showing:
   - Cut `#`
   - Start → End (`duration` in seconds)
   - Category (`dead_air`, `filler`, `retake`)
   - Surrounding words/context
   - Total time saved and resulting runtime

   Ask the user to approve all cuts, skip specific cut numbers, or adjust padding.

5. **Render cleaned media with FFmpeg**
   Once approved, construct an FFmpeg `filter_complex` trimming and concatenating the approved `keep` intervals (using `trim`/`atrim`, `setpts=PTS-STARTPTS`, `asetpts=PTS-STARTPTS`, and `concat=n=N:v=1:a=1` for video or `v=0:a=1` for audio-only), with a short `10–20ms` audio crossfade (`acrossfade`) or clean `aresample` if needed to avoid clicks:

   ```bash
   ffmpeg -y -i "editing/input/<filename>" \
     -filter_complex "<trim_and_concat_filter>" \
     -map "[outv]" -map "[outa]" \
     -c:v libx264 -preset medium -crf 18 -pix_fmt yuv420p \
     -c:a aac -b:a 192k \
     "editing/edits/<name>_clean.mp4"
   ```
   (For audio-only voiceovers, output `editing/edits/<name>_clean.wav` or `.mp3`.)

6. **Produce updated cleaned transcript**
   - Remap the kept word timestamps into the new cleaned timeline and save `editing/edits/<name>_clean.transcript.json` (or re-run `transcribe-video` on the cleaned file) so `add-motion-graphics` stays frame-accurate.
