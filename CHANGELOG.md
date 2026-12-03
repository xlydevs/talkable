# Changelog

All notable changes to this project are documented in this file.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and the project uses [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.4.3] - 2026-12-03

First release published on GitHub, with installers for the three systems
(macOS `.app` zip, Windows `.exe`, Linux `.AppImage` and `.deb`). Includes
everything below.

## [0.4.2] - 2026-12-01

### Added

- macOS app (Swift): on-device transcription with Apple Speech, hold or tap the
  right Command key, floating panel with live text, typing with clipboard
  fallback, preferences and a first-run guide.
- Windows and Linux app (Tauri v2): whisper.cpp transcription, optional AI
  polish and offline translation with Qwen3-0.6B, floating dictation panel,
  first-run guide.
- Global hotkey on all three systems: right Control on Windows and Linux, F6 as
  a fallback, Esc to cancel.
- Live text preview while you speak, resumable model downloads with size
  verification, and an offline indicator.
- Dictations over two minutes now paste what was captured, with a note.
- Languages: en-US, es-AR, es-ES, es-MX, es-CO, es-CL, pt-BR, fr-FR, it-IT, and
  offline translation between en, es, fr, pt, it and de.

[Unreleased]: https://github.com/xlydevs/talkable/compare/v0.4.3...HEAD
[0.4.3]: https://github.com/xlydevs/talkable/releases/tag/v0.4.3
[0.4.2]: https://github.com/xlydevs/talkable/releases/tag/v0.4.2
