# phonema

**100% pure-Blood Whisper GGML speech-to-text inference engine and mixed-precision model shrinker.**

- **Zero host I/O, zero C/C++, zero FFI, zero `unsafe`** (`caps: [.Scheduler]` only, for caller-provided `std.tasks.Tasks` CPU parallelism)
- **99+ languages** (Whisper v1/v2 99 languages & v3 100 languages), automatic language detection, timestamped segments, and offline speech-to-English translation
- **All classic GGML weight formats**: `F32`, `F16`, `Q8_0`, `Q5_1`, `Q5_0`, `Q4_1`, and `Q4_0`
- **Pure-Blood `shrink_ggml_q4_0`**: mixed-precision GGML compressor that re-quantizes large 2D weight matrices to compact `Q4_0` (4.5 bits/weight) while keeping 1D norms/biases, `conv1`/`conv2`, positional embeddings, and small/unaligned tensors verbatim
- **SIMD + parallel execution**: `std.simd.f32x8` FMA kernels with both zero-service sequential APIs (`transcribe`, `detect_language`) and thread-pool parallel APIs (`transcribe_par`, `detect_language_par`)

## Installation

```sh
blood pkg add github:tedin7/phonema@v0.1.1 --caps Scheduler
```

### Capabilities & Grants

`phonema` declares `caps: [.Scheduler]` (zero `.Fs`, `.Net`, `.Process`, `.Env`, `.Stdio`, `.Clock`, `.Random`, `.Db`, zero FFI, zero `unsafe`) and requires **no transitive grants**.
- Sequential entry points (`load_model`, `transcribe`, `detect_language`, `shrink_ggml_q4_0`) require zero services.
- Parallel entry points (`transcribe_par`, `detect_language_par`) require caller-provided `std.tasks.Tasks` (`.Scheduler`), satisfied with `provide { std.tasks.PoolTasks }`.

## Quickstart

### Transcribe or Translate 16 kHz Mono PCM Audio

```blood
namespace app

// Call from `main` or `test` inside `provide { std.tasks.PoolTasks } { ... }`.
pub fn run(move model_bytes: Vec<u8>, pcm16k: [f32]) -> phonema.TranscribeResult needs { std.tasks.Tasks } fails { phonema.Error } {
    let model = phonema.load_model(move model_bytes)?
    let opts = phonema.TranscribeOptions {
        lang: "auto",           // ISO code ("en", "it", ...) or "auto"
        translate_to_en: false, // true to translate spoken audio into English
        timestamps: true,
        max_tokens: 0,          // 0 = model default (n_text_ctx - 4)
        audio_ctx: 0,           // 0 = full encoder context (or dynamic if enabled)
        dynamic_audio_ctx: true,
    }
    phonema.transcribe_par(model, pcm16k, opts)?
}
```

### Compress a Whisper GGML Model to Mixed-Precision `Q4_0`

```blood
namespace app

pub fn compress_model(ggml_bytes: [u8]) -> Vec<u8> fails { phonema.Error } {
    let opts = phonema.ShrinkOptions {
        quantize_embeddings: true, // set false to keep decoder.token_embedding verbatim
        min_elements: 16384,       // preserve small 2D tensors verbatim
    }
    phonema.shrink_ggml_q4_0(ggml_bytes, opts)?
}
```

## Benchmarks

Measured with `blood 0.0.23` (`--release`, `transcribe_par` with `PoolTasks`) on a 16-vCPU Linux x86-64 host against standard `whisper.cpp` GGML models and real 16 kHz audio (`jfk.wav` 11.0 s English, `italian.wav` 8.0 s Italian):

### Mixed-Precision Model Compression (`shrink_ggml_q4_0`)

| Input Model | Options | Before | After | Reduction | Shrink Time |
|---|---|---:|---:|---:|---:|
| `ggml-base-q5_1.bin` | `quantize_embeddings: true` (default) | 56.94 MiB | 44.32 MiB | **-22.2%** (-12.62 MiB) | 795 ms |
| `ggml-base-q5_1.bin` | `quantize_embeddings: false` | 56.94 MiB | 49.07 MiB | **-13.8%** (-7.88 MiB) | 334 ms |
| `ggml-tiny-q5_1.bin` | `quantize_embeddings: true` (default) | 30.66 MiB | 24.15 MiB | **-21.2%** (-6.51 MiB) | 270 ms |

### Real-Audio Transcription & Parity

| Model | Audio | Context | Load | Inference | Speed | Lang | Transcript Parity |
|---|---|---|---:|---:|---:|---|---|
| `base-q5_1` (56.94 MiB) | `jfk.wav` (11.0 s) | full | 94 ms | 5141 ms | 2.1× RT | `en` | baseline |
| `base-q4_0` shrunk (44.32 MiB) | `jfk.wav` (11.0 s) | full | 57 ms | 3754 ms | 2.9× RT | `en` | 100% word-for-word parity |
| `base-q4_0` keep-emb (49.07 MiB) | `jfk.wav` (11.0 s) | full | 55 ms | 2208 ms | 5.0× RT | `en` | 100% exact parity |
| `base-q5_1` (56.94 MiB) | `italian.wav` (8.0 s) | full | 70 ms | 6072 ms | 1.3× RT | `it` | baseline |
| `base-q4_0` shrunk (44.32 MiB) | `italian.wav` (8.0 s) | full | 74 ms | 6875 ms | 1.2× RT | `it` | 100% word-for-word parity |
| `base-q4_0` keep-emb (49.07 MiB) | `italian.wav` (8.0 s) | full | 54 ms | 2601 ms | 3.1× RT | `it` | 100% word-for-word parity |
| `tiny-q5_1` (30.66 MiB) | `jfk.wav` (11.0 s) | dynamic | 39 ms | 1070 ms | 10.3× RT | `en` | baseline |
| `tiny-q4_0` shrunk (24.15 MiB) | `jfk.wav` (11.0 s) | dynamic | 36 ms | 1034 ms | 10.6× RT | `en` | 100% word-for-word parity |

## Limits

- Expects mono 16 kHz `f32` PCM samples normalized to `[-1.0, 1.0]` (audio container/WAV decoding is left to the caller so `phonema` needs no `.Fs` or host I/O capabilities).
- CPU-only execution (`std.simd.f32x8` + optional `std.tasks.Tasks`); no GPU acceleration.
- Greedy decoding with repetition guard and timestamp tracking (no beam search or VAD built in yet).
- Supports standard Whisper GGML `.bin` files (`magic == 0x67676d6c`, tensor types `F32`, `F16`, `Q8_0`, `Q5_1`, `Q5_0`, `Q4_1`, `Q4_0`); k-quants (`Q4_K` / `Q5_K` / `Q6_K`) and GGUF are not yet supported.
- No model weights or audio fixtures are bundled in this repository.

## Project Notice & License

This is an **independent community project, not part of Blood**. Parts of the implementation and test suite were developed with AI assistance and verified against real Whisper GGML models and audio samples.

Licensed under the [MIT License](LICENSE).
