# Changelog

## 0.2.3 — 10 December 2026

- Added timestamped caption correction in the meeting library.
- Preserved Whisper's untouched output as `transcript.raw.txt`.
- Tightened no-speech, entropy and log-probability decoding thresholds.
- Suppressed non-speech tokens and temperature-fallback repetition loops.
- Collapsed nearby duplicate segments and runaway repeated clauses.
- Clarified that rolling live Whisper transcription is not connected yet.

## 0.2.2 — 8 December 2026

- Removes near-identical microphone echo when the same speech exists in system audio.
- Preserves genuinely different overlapping speech as an interruption.
- Uses a persistent local signing identity for stable macOS permissions.
- Adds explicit permission status and refresh controls.

## 0.2.1 — 8 December 2026

- Adds contextual Nigerian vocabulary and custom terminology.
- Adds timestamped microphone and meeting-audio turns.
- Adds filler and interruption indicators.
- Adds copy, Markdown export, text export and meeting renaming.
- Introduces the redesigned Leetim interface and installable macOS bundle.
