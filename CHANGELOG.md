# Changelog

All notable changes to `phonema` are documented in this file.

## [Unreleased]

### Changed
- Upgraded to Blood `0.0.30` (toolchain pin, CI and docs; no source changes needed).

## [0.3.1] - 2026-12-30

### Added
- `encode_audio` / `encode_audio_par` and `decode_audio` / `decode_audio_par` APIs for encoding an audio window once and decoding multiple times with different options (#2, thanks `@anartz`).
- `initial_prompt` option in `TranscribeOptions` to bias decoding toward domain vocabulary, names, and punctuation (#2, thanks `@anartz`).

### Fixed
- Hardened `EncodedAudio` validation and prompt token budget handling.

## [0.3.0] - 2026-12-30

### Added
- Upgraded to Blood `0.0.28`.
- Strict RFC 3629 UTF-8 finite-state automaton (FSA) token masking (`0` `U+FFFD` / `0` broken multi-byte sequences).
- `Hnf2QatQ5Emb` mixed-precision compression profile (`93.42 MiB` `.phnz`, `191.7 MiB` Peak RSS for `whisper-small`).
- OpenAI Whisper decoding parity: `suppress_tokens`, `suppress_blank`, `max_initial_timestamp`, `logsumexp` timestamp grammar, `no_speech_threshold`, and >30 s chunk seekback anchored to closed segments.
- BloodPkg badge in README (#1, thanks `@TheCoderMage`) and published HuggingFace QAT weights (`Tomd7/whisper-small-phonema-hnf2-qat`).

## [0.2.0] - 2026-12-27

### Added
- Pure-Blood sub-4-bit quantization formats: `NF3_32` (`ftype=100`), `HNF2_32` (`ftype=101`), `HNF3_32` (`ftype=102`) with 32-point Walsh-Hadamard rotation (`fwht32_inplace`).
- `shrink_ggml` compression profiles (`Q4Balanced`, `Hnf3Clean`, `Compact`, `Ultra`, `Hnf2Qat`) and transparent `"PHNZS01\0"` pure-Blood Zstd container (`compress_model` / `decompress_model`).
- Sentence-level cross-segment repetition guard (periods `1..=48`).

### Fixed
- Whisper v3 128-mel spectrogram support and encoder context handling.

## [0.1.0] - 2026-12-27

### Added
- Initial pure-Blood Whisper GGML inference engine (`F32`, `F16`, `Q4_0`, `Q4_1`, `Q5_0`, `Q5_1`, `Q8_0`), 99+ languages, `transcribe` / `transcribe_par`, `detect_language` / `detect_language_par`.
