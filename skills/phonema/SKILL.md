---
name: phonema
description: Use when building, integrating, or debugging speech-to-text, Whisper GGML loading, sub-4-bit Walsh-Hadamard compression (NF3_32, HNF2_32, HNF3_32), PHNZS01 Zstd archives, or multilingual language detection in pure Blood with tedin7/phonema.
---

# phonema (Pure-Blood Whisper GGML STT)

Pure-Blood Whisper GGML speech-to-text inference engine and sub-4-bit mixed-precision compressor (`v0.3.1`, Blood `0.0.30`, MIT). Zero host I/O, zero C/C++, zero FFI, zero `unsafe`, zero external dependencies.

## Install

```sh
blood pkg add github:tedin7/phonema@v0.3.1 --caps Scheduler
```

## Capabilities

- `caps: [.Scheduler]` only — no `.Fs`, `.Net`, `.Process`, `.Env`, `.Stdio`, `.Tty`, `.Clock`, `.Random`, or `.Db`.
- Sequential APIs (`load_model`, `transcribe`, `encode_audio`, `decode_audio`, `detect_language`, `shrink_ggml`, `compress_model`, `decompress_model`) need zero services.
- Parallel APIs (`*_par`) require caller-provided `std.tasks.Tasks`, satisfied with `provide { std.tasks.PoolTasks }`.

## Quick API

```blood
// Accepts raw GGML .bin or PHNZS01\0 Zstd container from compress_model().
let model = phonema.load_model(move model_bytes)?
let opts = phonema.TranscribeOptions.default()
opts.lang = "auto"
opts.timestamps = true
opts.dynamic_audio_ctx = true
let res = phonema.transcribe_par(model, pcm16k, opts)?
```

Encode once (up to 30 s), decode many times:

```blood
let audio = phonema.encode_audio_par(model, pcm16k, opts)
let orig = phonema.decode_audio_par(model, audio, opts)?
opts.translate_to_en = true
let en = phonema.decode_audio_par(model, audio, opts)?
```

Compress & archive:

```blood
let shrunk = phonema.shrink_ggml(ggml_bytes, .Compact)? // Q4Balanced | Hnf3Clean | Compact | Ultra | Hnf2Qat | Hnf2QatQ5Emb
let archive = phonema.compress_model(shrunk)
```

## Key Exports

- `model.blood`: `load_model`, `transcribe`, `transcribe_par`, `encode_audio`, `encode_audio_par`, `decode_audio`, `decode_audio_par`, `detect_language`, `detect_language_par`, `detokenize`, `TranscribeOptions`, `TranscribeResult`, `Segment`, `WhisperModel`
- `shrink.blood`: `ShrinkProfile`, `ShrinkOptions`, `shrink_ggml`, `shrink_ggml_q4_0`, `shrink_ggml_with_options`, `compress_model`, `decompress_model`, `is_compressed_model`
- `ggml.blood`: `GGML_TYPE_*`, `FTYPE_NF3_32=100`, `FTYPE_HNF2_32=101`, `FTYPE_HNF3_32=102`, `fwht32_inplace`
- `langs.blood`: `lang_code`, `lang_id`, `lang_name`, `lang_codes` (`LANG_COUNT_V2=99`, `LANG_COUNT_V3=100`)

## Common Pitfalls

- Input must be mono 16 kHz `f32` PCM normalized to `[-1.0, 1.0]`. Decode WAV/Opus/MP3 outside `phonema`.
- Zero-shot 2.5-bit PTQ degrades WER sharply; use `Q4Balanced` for zero-training shrinking or pair `Hnf2Qat`/`Hnf2QatQ5Emb` with QAT-trained checkpoints (`Tomd7/whisper-small-phonema-hnf2-qat`).
- Ambient noise (`-50..-30 dBFS`) requires an upstream VAD (e.g., `tedin7/soglia`).
- K-quants (`Q4_K`/`Q5_K`/`Q6_K`) and GGUF are not yet supported.
- Never add `.Fs` or `unsafe` to `phonema`.

## Inspect & Verify

```sh
blood map --sig
blood check && blood lint && BLOOD_NO_VERDICT_CACHE=1 blood test
```
