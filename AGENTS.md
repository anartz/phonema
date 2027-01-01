# AGENTS.md — `phonema`

Guidelines for AI coding agents working in `tedin7/phonema`.

## Mission & Invariants

- Pure-Blood Whisper GGML speech-to-text engine and sub-4-bit compressor (`Blood 0.0.30`, MIT).
- Keep `caps: [.Scheduler]` ONLY. Never add `.Fs`, `.Net`, `.Process`, `.Env`, `.Stdio`, `.Tty`, `.Clock`, `.Random`, or `.Db`.
- Zero C/C++, zero FFI, zero `unsafe`, zero external dependencies.
- Keep sequential APIs zero-service (`transcribe`, `encode_audio`, `decode_audio`, `detect_language`, `shrink_ggml`, `compress_model`).
- Parallel `*_par` APIs use caller-provided `std.tasks.Tasks` (`provide { std.tasks.PoolTasks }`).

## Repository Map

- `lib.blood` — package version (`VERSION`)
- `error.blood` — `Error` type
- `langs.blood` — 99/100 Whisper languages and ISO alias normalization
- `mel.blood` — 16 kHz FFT400 & log-Mel spectrogram
- `ggml.blood` — GGML parser, classic + `NF3_32`/`HNF2_32`/`HNF3_32` kernels, `fwht32_inplace`
- `ops.blood` — SIMD (`std.simd.f32x8`) matvec, layer norm, attention, parallel helpers
- `model.blood` — `load_model`, `transcribe*`, `encode_audio*`, `decode_audio*`, `detect_language*`, UTF-8 FSA masking
- `shrink.blood` — `ShrinkProfile`, `shrink_ggml*`, `"PHNZS01\0"` Zstd container (`compress_model`/`decompress_model`)
- `phonema_tests.blood` — test suite
- `skills/phonema/SKILL.md` — agent skill reference

## Verification

```sh
blood map --sig
blood check && blood lint && BLOOD_NO_VERDICT_CACHE=1 blood test
```

## Contributing Rules

- Read `JOIN.md`, `CONTRIBUTING.md`, and `docs/ROADMAP.md` before large edits.
- Do not commit model weights or large audio fixtures.
- Add targeted unit tests in `phonema_tests.blood` for every bug fix or new helper.
