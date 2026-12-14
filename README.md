# Leetim Meeting Companion

[![macOS](https://github.com/Larriemoses/leetim-meeting-companion/actions/workflows/macos.yml/badge.svg)](https://github.com/Larriemoses/leetim-meeting-companion/actions/workflows/macos.yml)
[![MIT License](https://img.shields.io/badge/license-MIT-22c55e.svg)](LICENSE)

A consent-forward, local-first meeting recorder and transcription application.
The macOS adapter is the first implementation; Windows and Linux are planned
around the same session and transcript contract.

> **Open-source developer preview.** This is experimental software, not a
> production transcription service. Use synthetic or non-confidential audio
> while testing and verify every transcript before relying on it.

![Privacy-safe illustration of the Leetim Meeting Companion library and transcript editor](assets/meeting-companion-preview.svg)

## Project status

The macOS vertical slice works today and is open for testing, focused pull
requests and forks. Accuracy, live transcription and cross-platform capture are
active research and engineering areas. See the [roadmap](ROADMAP.md), choose a
[`good first issue`](https://github.com/Larriemoses/leetim-meeting-companion/labels/good%20first%20issue),
or review work marked [`help wanted`](https://github.com/Larriemoses/leetim-meeting-companion/labels/help%20wanted).

## Requirements

- macOS 15 or later
- Apple Silicon recommended
- Full Xcode for app signing and packaging
- `whisper.cpp` `whisper-cli`
- `ggml-large-v3-turbo-q5_0.bin` (recommended)

## Development

```bash
swift build
swift test
swift run LeetimMeetingCompanion
```

## Package for macOS

```bash
chmod +x Scripts/create-local-signing-identity.sh
Scripts/create-local-signing-identity.sh
chmod +x Scripts/package-macos.sh
Scripts/package-macos.sh
ditto "dist/Leetim Meeting Companion.app" "/Applications/Leetim Meeting Companion.app"
open "/Applications/Leetim Meeting Companion.app"
```

The local signing identity keeps one stable macOS privacy identity across
development updates. It is only for the Mac that created it. Public
distribution still requires an Apple Developer ID signature and notarization.

On first recording, macOS asks for **Screen & System Audio Recording** and **Microphone** permission. Restart the app after granting Screen Recording permission.

Recordings are stored in `~/Documents/Leetim Meetings/` and are local by default.

## Local Whisper setup

```bash
brew install whisper.cpp
mkdir -p "$HOME/Library/Application Support/Leetim/Models"
curl -L --fail --continue-at - \
  -o "$HOME/Library/Application Support/Leetim/Models/ggml-large-v3-turbo-q5_0.bin" \
  "https://huggingface.co/ggerganov/whisper.cpp/resolve/main/ggml-large-v3-turbo-q5_0.bin"
```

The model stays outside Git. Leetim automatically checks the Homebrew binary
and Application Support model locations; Settings can override either path.

## Current vertical slice

- Menu-bar UI
- Explicit consent confirmation
- Persistent red recording state
- ScreenCaptureKit system-audio capture
- Separate microphone capture
- Local meeting library
- Local `whisper.cpp` transcription
- Automatic Homebrew Whisper and local model discovery
- Model picker with fast Turbo Q5 and accuracy-first Large V3 Q5 support
- Nigerian names and places context with a custom vocabulary
- Timestamped microphone and meeting-audio speaker turns
- Filler-word and overlap/interruption indicators
- Conservative decoder-hallucination and repeated-phrase filtering
- Per-caption correction with an untouched raw transcript for audit
- One-click re-transcription with an automatic backup of the previous transcript
- Copy, Markdown export and plain-text export
- Leetim-branded library and menu-bar experience
- Markdown transcript export
- Permission status that does not repeatedly prompt after denial
- Stable local signing workflow for permission persistence across updates
- Cross-track echo removal for loudspeaker and played-media recordings

## Privacy

Recordings and transcripts remain in `~/Documents/Leetim Meetings/`. The app
does not upload them. Recording begins only after a visible user action and an
explicit confirmation that participants have been informed. Read
[PRIVACY.md](PRIVACY.md) before deploying or modifying recording behaviour.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md), [SECURITY.md](SECURITY.md) and
[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md). Never attach private meeting
audio or unredacted transcripts to public issues.

You are welcome to use the project, fork it for your own experiments or
contribute generally useful improvements upstream. Please open an issue before
substantial privacy, recording or architecture changes.

## Cross-platform product

See [CROSS_PLATFORM_ARCHITECTURE.md](CROSS_PLATFORM_ARCHITECTURE.md). The production UI and transcript state will be shared, while capture remains native:

- macOS — ScreenCaptureKit
- Windows — WASAPI loopback
- Linux — PipeWire with PulseAudio fallback

The UI-facing provisional/final transcript contract is implemented. Connecting it
to rolling Whisper audio windows is the next milestone; version 0.2.5 still
produces the authoritative transcript after recording stops.

## Public distribution still required

Sign with an Apple Developer ID certificate, notarize, and package as a DMG
before distributing a release to users outside local development.

## Licence

Leetim Meeting Companion is released under the [MIT Licence](LICENSE).
