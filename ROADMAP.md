# Roadmap

Leetim Meeting Companion is an experimental, local-first meeting transcription
project. This roadmap describes direction, not delivery promises. Community
feedback and tested contributions can change the order of work.

## Available in 0.2.5

- Consent confirmation and a persistent recording indicator.
- Separate macOS system-audio and microphone capture.
- Local whisper.cpp transcription with selectable models.
- Timestamped source-aware turns, correction, re-transcription and export.
- Local meeting library and launch-at-login support.
- Conservative echo and repeated-hallucination filtering.

## Current milestone — trustworthy macOS preview

- Build a reproducible synthetic-audio accuracy benchmark.
- Connect rolling transcription windows to the live transcript interface.
- Improve silence detection, confidence handling and recovery from noisy audio.
- Test VoiceOver, keyboard navigation and reduced-motion behaviour.
- Simplify first-run model installation without bundling model weights.

## Next milestone — shared transcription core

- Move window reconciliation, checkpoints and transcript state into a shared core.
- Evaluate Rust with whisper-rs for portable transcription and storage logic.
- Add crash-safe checkpoints and resumable post-meeting transcription.
- Define a diarization evaluation harness before selecting a speaker model.

## Later exploration

- Windows capture adapter using WASAPI loopback.
- Linux capture adapter using PipeWire with PulseAudio fallback.
- Optional, explicit Leetim knowledge and summary integration.
- Signed and notarized macOS distribution when sustainable.

## Non-goals for the preview

- Covert recording or bypassing meeting consent.
- Uploading audio by default.
- Claiming perfect speaker identity or transcription accuracy.
- Production support guarantees.

See open issues labelled `good first issue` or `help wanted` for work that is
ready to discuss. Substantial privacy or architecture changes should begin with
an issue before a pull request.
