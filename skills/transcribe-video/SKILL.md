---
name: transcribe-video
description: Run WhisperX on an audio or video file in editing/input/ to produce exact word-level timestamps (supporting English, Kannada, and multilingual audio) and save <name>.json and <name>.txt to editing/transcripts/ without modifying the source file.
---

# Transcribe Video Skill

Use this skill to generate word-aligned transcripts from raw recordings (MP4, MOV, WAV, MP3, M4A) placed in `editing/input/`.

## Rules
- **Never modify, rename, or overwrite** source media in `editing/input/`.
- Always produce both `editing/transcripts/<name>.json` (full word-level alignment data) and `editing/transcripts/<name>.txt` (human-readable timestamped transcript).
- Preserve exact word-level `start` and `end` timestamps for downstream cut detection and motion-graphics beat mapping.

## Supported Languages
- **English**: `--language en`
- **Kannada**: `--language kn` (note: if WhisperX wav2vec2 alignment does not support a specific language model or fails alignment, fall back to `--no_align` or `openai-whisper --word_timestamps True` and note the precision difference).
- **Auto-detect / Multilingual / Code-switched**: omit `--language` for auto-detection, or specify the primary spoken language (`en` or `kn`).

## Workflow

1. **Locate input media**
   - Confirm the target file exists in `editing/input/<filename>` (derive `<name>` as the filename stem without extension).
   - Ensure `editing/transcripts/` exists.

2. **Run WhisperX**
   Choose CPU (`--compute_type int8 --device cpu`) or GPU (`--compute_type float16 --device cuda`) depending on hardware availability:

   ```bash
   whisperx "editing/input/<filename>" \
     --model large-v3 \
     --output_dir "editing/transcripts" \
     --output_format all \
     --compute_type int8 \
     --device cpu
   ```

   - For **English**: add `--language en`.
   - For **Kannada**: add `--language kn`. If alignment fails for Kannada due to missing wav2vec2 alignment weights, re-run with `--no_align` or use the `openai-whisper` fallback:
     ```bash
     whisper "editing/input/<filename>" --model large-v3 --language kn --word_timestamps True --output_dir "editing/transcripts" --output_format json
     ```
   - For faster local testing on CPU, `--model medium` or `--model small` may be used when explicitly requested.

3. **Verify outputs**
   - Confirm `editing/transcripts/<name>.json` and `editing/transcripts/<name>.txt` exist and are non-empty.
   - If WhisperX generated extra sidecar formats (`.srt`, `.vtt`, `.tsv`), you may keep them or clean them up, as long as `<name>.json` and `<name>.txt` are present.
   - Inspect `<name>.json` to verify `segments` contain `words` arrays with `word`, `start`, and `end` keys.

4. **Report summary**
   - Share detected language, total duration, segment/word count, and the paths to `editing/transcripts/<name>.json` and `editing/transcripts/<name>.txt`.
