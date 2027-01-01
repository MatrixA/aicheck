# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.3.0] - 2027-01-01

### Added

- AICheck reads the active C2PA manifest's `c2pa.created` actions to identify Seedream, Seedance and OpenAI model IDs, BFL series, Luma and Ideogram backend versions, and Kling as a provider.
- The CLI shows C2PA validation status next to the model. JSON reports include the status in signal details and in `attribution.c2pa_validation` for C2PA attributions. Invalid manifests cannot supply a model, and ingredient manifests cannot determine the file's attribution.
- AICheck now reads C2PA manifests in PDFs and recognizes Google AI through C2PA generator metadata and XMP credits.
- A shared parser reads AIGC labels in EXIF, MP4 and TC260 XMP metadata. It recognizes MiniMax, Vidu and Kling, and reports the shared Alibaba producer code as `wan` for videos and `qwen/wan` for images.

### Changed

- Reports distinguish embedded declarations from heuristic clues. JSON summaries count `declared` and `heuristic_only` files. The existing `ai_generated` flag still counts both. Heuristic clues alone never identify a provider.
- Rust callers using struct literals must supply the new `Signal` fields (`model`, `scope`, `evidence_field`, `raw_value`, `evidence`) and `FileReport` fields (`attribution`, `evidence_level`). Callers can also use `SignalBuilder` and `FileReport::from_signals`.

### Fixed

- C2PA detection uses the file's content type, so JPEGs saved with a `.png` extension retain their attribution.
- Video detection checks for markers inside H.264/H.265 SEI units. Raw byte matches alone count as low-confidence heuristics.
- Tool matching respects word boundaries and checks only names and versions in `claim_generator_info`. Words such as “audio” and “swan” no longer trigger Udio or Wan matches.

## [0.2.0] - 2026-03-13

### Added

- 10 new AI tool recognitions: Grok, Gemini, Jimeng (即梦), Luma, Hailuo (海螺), Pixverse, Genmo, Haiper, Hume, Fish Audio (51 → 61 tools)
- Video frame watermark analysis: extracts keyframes via `ffmpeg` and runs DWT-DCT analysis on video content
- Creation software detection: displays non-AI tools (FFmpeg, Remotion, Premiere, etc.) as informational metadata
- 9 new MP4 SEI watermark markers: Sora, Runway, Pika, Luma, Hailuo, Pixverse, Vidu, Genmo, Haiper
- Metadata stripping hint when no signals are detected (all 7 languages)

### Fixed

- Udio pattern matching: `udio.com` → `udio` for broader text matching

## [0.1.0] - 2025-06-01

### Added

- CLI commands: `aic check [PATHS]` and `aic info <FILE>`
- C2PA manifest detection and validation
- XMP/IPTC metadata analysis for AI provenance signals
- EXIF heuristic analysis
- PNG text chunk inspection
- MP4 container metadata parsing
- ID3 audio tag detection
- WAV container metadata analysis
- Filename pattern matching for known AI tools
- Audio spectral analysis for synthetic content
- Invisible watermark detection (DWT-DCT)
- Confidence tiers: HIGH, MEDIUM, LOW
- Support for image formats: JPEG, PNG, WebP, AVIF, HEIF, TIFF, GIF, BMP
- Support for video formats: MP4, MOV, AVI, WebM
- Support for audio formats: MP3, M4A, WAV
- Support for document formats: PDF
- JSON output mode (`--json`)
- Quiet mode (`--quiet`)
- Deep analysis mode (`--deep`)
- Internationalization support for 7 languages (en, de, es, hi, ja, ko, zh-CN)
- Rustdoc documentation with GitHub Pages deployment
