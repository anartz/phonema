# phonema Roadmap

This roadmap separates what `phonema` already ships today from what is planned next toward `v1.0`.

## What `phonema` does today (`v0.3.1`)

- **Pure-Blood Whisper GGML inference (`caps: [.Scheduler]`):** zero host I/O, zero C/C++, zero FFI, zero `unsafe`, zero external dependencies (Blood `0.0.28`).
- **Encode/decode split & prompting:** `encode_audio` / `encode_audio_par` and `decode_audio` / `decode_audio_par` (#2) allow encoding up to 30 s once and decoding multiple times with different languages, translation flags, timestamps, or `initial_prompt`.
- **Full language & translation support:** Whisper v1/v2 (99 languages) and v3 (100 languages, 128-mel), canonical ISO alias normalization (`langs.blood`), automatic language detection (`detect_language` / `detect_language_par`), and speech-to-English translation.
- **Production decoding fidelity:** strict RFC 3629 UTF-8 FSA token masking (`0` `U+FFFD` across non-Latin scripts), OpenAI-compatible `suppress_tokens`, `suppress_blank`, `max_initial_timestamp`, `logsumexp` timestamp grammar, `no_speech_threshold`, cross-segment repetition guard (periods `1..=48`), and >30 s chunk seekback anchored to closed segments.
- **Classic + sub-4-bit tensor formats (`ggml.blood`):** `F32`, `F16`, `Q4_0`, `Q4_1`, `Q5_0`, `Q5_1`, `Q8_0`, plus `NF3_32` (`ftype=100`, 3.50 bpw), `HNF2_32` (`ftype=101`, 2.50 bpw), and `HNF3_32` (`ftype=102`, 3.50 bpw) with 32-point Walsh-Hadamard rotation (`fwht32_inplace`).
- **Model shrinking & archive container (`shrink.blood`):** `shrink_ggml` profiles (`Q4Balanced`, `Hnf3Clean`, `Compact`, `Ultra`, `Hnf2Qat`, `Hnf2QatQ5Emb`) and transparent `"PHNZS01\0"` pure-Blood Zstd container (`compress_model` / `decompress_model`).
- **SIMD & zero-alloc parallelism (`ops.blood`):** `std.simd.f32x8` FMA kernels, pre-rotated FWHT activation dot products, reusable scratch buffers, and both zero-service sequential APIs and `std.tasks.Tasks` parallel APIs.
- **Verified CI:** GitHub Actions runs `blood check`, `blood lint`, and `BLOOD_NO_VERDICT_CACHE=1 blood test` on Blood `0.0.28`.

## How we're expanding it

### `v0.4.0` — Ergonomics & Confidence Signals
Focused, low-risk improvements suitable for first-time contributors:
- Per-segment `avg_logprob` and `no_speech_prob` on `TranscribeSegment` ([#3](https://github.com/tedin7/phonema/issues/3)).
- Pure in-memory `pcm16_le_to_f32` and `parse_wav_pcm16_mono_16k` helpers keeping zero `.Fs` capability ([#4](https://github.com/tedin7/phonema/issues/4)).
- Custom `extra_suppress_tokens` / hotwords control in `TranscribeOptions` ([#5](https://github.com/tedin7/phonema/issues/5)).

### `v0.5.0` — Broader Checkpoint Compatibility & Higher Accuracy
- K-quant dequantizers and SIMD dot kernels (`Q4_K`, `Q5_K`, `Q6_K`) in `ggml.blood` for direct `whisper.cpp` K-quant checkpoint loading ([#6](https://github.com/tedin7/phonema/issues/6)).
- Optional beam search decoder (`beam_size > 1`) in `model.blood` keeping greedy decoding zero-overhead and bit-identical ([#7](https://github.com/tedin7/phonema/issues/7)).

### `v0.6.0` — Streaming & Real-Time Long Audio
- Streaming / per-segment callback API (`transcribe_stream` / `transcribe_stream_par`) for >30 s recordings ([#8](https://github.com/tedin7/phonema/issues/8)).
- Optional lightweight pure-Blood energy/spectral VAD hook to reduce ambient-noise hallucinations (keeping it opt-in and zero-I/O).

### `v1.0.0` — Stable Pure-Blood ASR Crate
- Frozen public API contract and semver stability aligned with Blood `1.0`.
- GGUF container reader evaluation (pure Blood, zero FFI).
- Expanded cross-architecture benchmark matrix (`x86_64`, `aarch64`, multi-core scaling).

Want to help? Pick an issue and follow [`JOIN.md`](../JOIN.md).
