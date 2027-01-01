# Contributing to phonema

Thanks for considering a contribution to `phonema`!

## Core Design Constraints

`phonema` is intentionally minimal and auditable:
- **Zero host I/O, zero FFI, zero `unsafe`, zero external dependencies.**
- **`caps: [.Scheduler]` only** (for caller-provided `std.tasks.Tasks` in `*_par` entry points; sequential entry points must require zero services).
- **No bundled model weights or audio binaries** in git — unit tests construct synthetic tensors/mel inputs or deterministic fixtures in Blood.

## Toolchain Setup

Install **Blood `0.0.30`** (matching `package.blood`) and verify locally:

```sh
blood --version
blood check
blood lint
BLOOD_NO_VERDICT_CACHE=1 blood test
```

All 3 commands run in GitHub Actions CI on every pull request and must pass with zero lint findings.

## Repository Layout

| File | Responsibility |
|---|---|
| `package.blood` / `lib.blood` | Package manifest (`caps: [.Scheduler]`) and public namespace entry |
| `error.blood` | Public `Error` variants |
| `langs.blood` | Whisper v1/v2 (99) & v3 (100) language table + ISO alias normalization |
| `mel.blood` | 16 kHz PCM → log-mel spectrogram (80 / 128 mel bins) |
| `ggml.blood` | GGML header/tensor parser, `f16` conversion, FWHT32, dequantizers & dot kernels (`F32`, `F16`, `Q4_0`, `Q4_1`, `Q5_0`, `Q5_1`, `Q8_0`, `NF3_32`, `HNF2_32`, `HNF3_32`) |
| `ops.blood` | SIMD (`std.simd.f32x8`) tensor ops, attention, LayerNorm, GELU, Conv1D |
| `model.blood` | Whisper encoder/decoder, `encode_audio` / `decode_audio`, UTF-8 FSA token masking, timestamp grammar, `initial_prompt`, chunking |
| `shrink.blood` | `shrink_ggml` mixed-precision quantizer + `"PHNZS01\0"` Zstd container (`compress_model` / `decompress_model`) |
| `phonema_tests.blood` | Full unit & regression test suite |

## Pull Request Guidelines

1. **Keep PRs focused and atomic** (ideally one bugfix, kernel, or feature per PR).
2. **Add at least one regression test** in `phonema_tests.blood` covering your change.
3. **Preserve capability discipline:** do not add `.Fs`, `.Net`, `.Process`, `.Env`, or external packages to `package.blood`.
4. **Run before opening:** `blood check && blood lint && BLOOD_NO_VERDICT_CACHE=1 blood test`.
5. Look for issues tagged [`good first issue`](https://github.com/tedin7/phonema/labels/good%20first%20issue) or [`help wanted`](https://github.com/tedin7/phonema/labels/help%20wanted) if you want a scoped starting point.
