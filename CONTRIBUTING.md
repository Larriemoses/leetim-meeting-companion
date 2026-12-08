# Contributing

Thank you for helping build Leetim Meeting Companion.

## Before opening a pull request

1. Open an issue for substantial product, privacy or architecture changes.
2. Keep recording consent visible and explicit.
3. Never commit recordings, transcripts, model files, credentials or personal data.
4. Add tests for changed transcript, permission or storage behaviour.
5. Run `swift test` and `swift build`.

## Development

```bash
brew install whisper.cpp
swift test
swift run LeetimMeetingCompanion
```

Use synthetic recordings when reproducing bugs. If a real transcript is needed,
redact names and private details before posting it publicly.

## Pull requests

Describe the user problem, implementation, privacy impact and verification.
Small, focused pull requests are easier to review and release safely.
