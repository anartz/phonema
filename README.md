<div align="center">
  <a href="https://tedin7.github.io/phonema/">
    <img src="site/headline.png" alt="phonema — Pure-Blood Whisper GGML Speech-to-Text and Sub-4-Bit Compressor" width="800">
  </a>

  <p><strong>99+ languages. 93.42 MiB model. Zero C.</strong></p>

  <p>Pure-Blood Whisper GGML speech-to-text inference engine and sub-4-bit Walsh-Hadamard model compressor with zero FFI and zero host I/O.</p>

  <p>
    <a href="https://tedin7.github.io/phonema/"><strong>Live Site</strong></a> ·
    <a href="skills/phonema/SKILL.md">Agent Skill</a> ·
    <a href="docs/ROADMAP.md">Roadmap</a> ·
    <a href="JOIN.md">Join with an agent</a> ·
    <a href="CONTRIBUTING.md">Contributing</a> ·
    <a href="llms.txt">llms.txt</a>
  </p>

  <p>
    <a href="https://github.com/tedin7/phonema/actions/workflows/ci.yml"><img src="https://github.com/tedin7/phonema/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
    <a href="https://bloodpkg.org/pkg/tedin7/phonema/"><img src="https://bloodpkg.org/badge/tedin7/phonema.svg" alt="BloodPkg"></a>
    <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue.svg" alt="License: MIT"></a>
    <a href="https://github.com/anomalyco/blood"><img src="https://img.shields.io/badge/blood-0.0.28-e3142b.svg" alt="Blood"></a>
  </p>

  <p>
    <a href="https://tedin7.github.io/phonema/"><picture><source srcset="site/demo.webp" type="image/webp"><img src="site/headline.png" width="800" alt="phonema animated waveform to Whisper Mel spectrogram and sub-4-bit compression demo"></picture></a>
  </p>
</div>

> [!WARNING]
> **Pre-alpha toolchain.** `phonema` is built on [Blood `0.0.28`](https://github.com/anomalyco/blood) (pre-alpha). Independent community project, not part of Blood. Parts of the implementation and test suite were developed with AI assistance and verified against real Whisper GGML models and audio samples.

- **Zero host I/O, zero C/C++, zero FFI, zero `unsafe`** (`caps: [.Scheduler]` only, for caller-provided `std.tasks.Tasks` CPU parallelism; zero external dependencies; Blood `0.0.28`)
- **99+ languages** (Whisper v1/v2 99 languages & v3 100 languages, plus canonical ISO alias normalization `iw→he`, `jv→jw`, `fil→tl`, `nb→no`, `in→id`, `cmn→zh`), automatic language detection, timestamped segments, and offline speech-to-English translation
- **Production Whisper decoding fidelity:** strict RFC 3629 UTF-8 finite-state automaton (FSA) token masking (`0` `U+FFFD` / `0` broken multi-byte codepoints across all non-Latin scripts), OpenAI-compatible `suppress_tokens` / `suppress_blank` / `max_initial_timestamp` / `logsumexp` timestamp grammar / `no_speech_threshold`, cross-segment repetition guard, and >30 s chunk seekback anchored to closed segments
- **Classic GGML + Pure-Blood Sub-4-Bit Formats**: `F32`, `F16`, `Q8_0`, `Q5_1`, `Q5_0`, `Q4_1`, `Q4_0`, plus **`NF3_32`** (`ftype = 100`, 3.50 bpw), **`HNF2_32`** (`ftype = 101`, 2.50 bpw Walsh-Hadamard 2-bit), and **`HNF3_32`** (`ftype = 102`, 3.50 bpw Walsh-Hadamard 3-bit)
- **Pure-Blood `shrink_ggml` & `compress_model`**: mixed-precision profiles (`Q4Balanced`, `Hnf3Clean`, `Compact`, `Ultra`, `Hnf2Qat`, `Hnf2QatQ5Emb`) plus a transparent `"PHNZS01\0"` pure-Blood `std.compress.zstd` container auto-decompressed by `load_model` — achieving **-27.0%** zero-training (`Q4Balanced` + Zstd, nearly lossless) and **-45.9% compressed / -47.2% raw vs `Q5_1` (`-79.4%` raw vs `F16`, `-29.3%` Peak RSS)** (`Hnf2QatQ5Emb` multilingual 2.5-bit Walsh-Hadamard QAT + `Q5_1` embeddings: `93.42 MiB` `.phnz` / `191.7 MiB` Peak RSS for full 12×12 `whisper-small`, **12.9%–17.1% faster** than `Q5_1` on `1–8` cores)
- **SIMD + zero-allocation parallel execution**: `std.simd.f32x8` FMA kernels, pre-rotated FWHT activation dot products (`dot_row_hnf2_32_rot` / `dot_row_hnf3_32_rot`), reusable scratch buffers across encoder/decoder steps, and both zero-service sequential APIs (`transcribe`, `detect_language`) and thread-pool parallel APIs (`transcribe_par`, `detect_language_par`)

## How It Works

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="site/flow-dark.svg">
    <img src="site/flow-light.svg" width="800" alt="phonema architecture flow: 16kHz PCM and .phnz model into pure-Blood Whisper SIMD into timestamped text in 99+ languages">
  </picture>
</p>

## Installation

```sh
blood pkg add github:tedin7/phonema@v0.3.1 --caps Scheduler
```

## You need | You write

| You need | You write |
| --- | --- |
| Load raw GGML `.bin` or `.phnz` Zstd model | `let model = phonema.load_model(move model_bytes)?` |
| Transcribe 16 kHz mono PCM (parallel) | `let res = phonema.transcribe_par(model, pcm16k, opts)?` |
| Encode once, decode in two languages | `let a = phonema.encode_audio_par(model, pcm16k, opts)`<br>`let s = phonema.decode_audio_par(model, a, opts)?` |
| Detect spoken language automatically | `let code = phonema.detect_language_par(model, pcm16k)?` |
| Shrink + Zstd-compress a checkpoint | `let s = phonema.shrink_ggml(ggml_bytes, .Compact)?`<br>`let z = phonema.compress_model(s)` |

## Agent Skill

```sh
npx skills add tedin7/phonema
```

See [`skills/phonema/SKILL.md`](skills/phonema/SKILL.md) and [`AGENTS.md`](AGENTS.md).

### Capabilities & Grants

`phonema` declares `caps: [.Scheduler]` (zero `.Fs`, `.Net`, `.Process`, `.Env`, `.Stdio`, `.Tty`, `.Clock`, `.Random`, `.Db`, zero FFI, zero `unsafe`, zero external dependencies) and requires **no transitive grants**.
- Sequential entry points (`load_model`, `transcribe`, `encode_audio`, `decode_audio`, `detect_language`, `shrink_ggml`, `shrink_ggml_q4_0`, `compress_model`, `decompress_model`) require zero services.
- Parallel entry points (`transcribe_par`, `encode_audio_par`, `decode_audio_par`, `detect_language_par`) require caller-provided `std.tasks.Tasks` (`.Scheduler`), satisfied with `provide { std.tasks.PoolTasks }`.

## Quickstart

### Transcribe or Translate 16 kHz Mono PCM Audio

```blood
namespace app

// Call from `main` or `test` inside `provide { std.tasks.PoolTasks } { ... }`.
// `model_bytes` may be either raw GGML `.bin` or a `compress_model()` Zstd container (`PHNZS01\0`).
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

### Encode Once, Decode Many Times

`encode_audio_par` runs the encoder once over up to 30 s of audio, and `decode_audio_par` can then be called as many times as needed with other options (`lang`, `translate_to_en`, `timestamps`, `initial_prompt`, ...), without paying for the encoder again:

```blood
namespace app

/// What was said, as it was said and in English.
pub fn both(model: phonema.WhisperModel, pcm16k: [f32]) -> (str, str) needs { std.tasks.Tasks } fails { phonema.Error } {
    let opts = phonema.TranscribeOptions.default()
    let audio = phonema.encode_audio_par(model, pcm16k, opts)
    let said = phonema.decode_audio_par(model, audio, opts)?
    opts.translate_to_en = true
    let english = phonema.decode_audio_par(model, audio, opts)?
    (said.text, english.text)
}
```

`encode_audio` and `decode_audio` are the same without `std.tasks.Tasks`. For audio longer than 30 s use `transcribe` / `transcribe_par`.

### Initial Prompt

`initial_prompt` is text the model takes as said just before the audio, so it tends to write as it is written there: names, technical words, punctuation. Up to half of the text context is used (its last 223 tokens in Whisper models).

```blood
namespace app

pub fn with_names() -> phonema.TranscribeOptions {
    let opts = phonema.TranscribeOptions.default()
    opts.initial_prompt = "FindStep, TextField, phonema."
    opts
}
```

### Sub-4-Bit Mixed-Precision Compression & Zstd Archive

```blood
namespace app

pub fn compress_compact_archive(ggml_bytes: [u8]) -> Vec<u8> fails { phonema.Error } {
    let shrunk = phonema.shrink_ggml(ggml_bytes, .Compact)?
    phonema.compress_model(shrunk)
}
```

### Sub-4-Bit Quantization Architecture

- **`FTYPE_NF3_32 = 100`** (14 B / 32 weights = 3.50 bpw): 2 B `f16` scale + 12 B packed 3-bit indices (`NF3_LUT` Gaussian Lloyd-Max codebook) with 3-iteration alternating optimal-scale projection. Used for non-zero-mean `decoder.token_embedding.weight`.
- **`FTYPE_HNF3_32 = 102`** (14 B / 32 weights = 3.50 bpw): 32-point normalized Fast Walsh-Hadamard Transform (`fwht32_inplace`) + `NF3_32`. Smears heavy-tailed weight outliers across all 32 coordinates (+1.1 to +5.5 dB SQNR over unrotated `NF3_32` at identical size) and protects post-GELU `mlp.2` (`down_proj`) layers.
- **`FTYPE_HNF2_32 = 101`** (10 B / 32 weights = 2.50 bpw): `fwht32_inplace` + 2-bit Gaussian Lloyd-Max (`NF2_LUT`) with 3-iteration optimal-scale projection. Applied to LayerNorm-input projections (`mlp.0`, encoder `key`/`value`, etc.). At inference, activations are FWHT-rotated once per input vector/chunk and dotted directly against packed weights without inverse-transforming weights.
- **`F32 -> F16`**: large 2D/3D `F32` tensors (`positional_embedding`, `F32` `conv1`/`conv2`) are halved to `F16` losslessly.
- **Zstd Container (`"PHNZS01\0"`)**: optional pure-Blood `std.compress.zstd` archive wrapper transparently decompressed inside `load_model`.

## Benchmarks

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="site/bench-dark.svg">
    <img src="site/bench-light.svg" width="800" alt="phonema benchmark chart comparing whisper-small sizes, Peak RSS, and CPU speed across F16, Q5_1, Q4Balanced, and Hnf2QatQ5Emb">
  </picture>
</p>

### 1. Same-Harness Out-of-Distribution & Multilingual Pure-Blood `0.0.28` Benchmark (`v0.3.0`, `--release`)

All five models (`FP16 465.01 MiB`, `ggml-small-q5_1.bin 181.28 MiB`, `v1 86.65 MiB`, `W3.5 93.39 MiB`, and `v2 93.42 MiB`) were evaluated inside the **exact same compiled pure-Blood `phonema v0.3.0` binary** (`Blood 0.0.28`, `--release`, `7,992` transcriptions, `0` `U+FFFD`, `0` invalid UTF-8). Against PyTorch `FP32` CPU dequantizing the exact shipped `.phnz` binary weights, pure-Blood `phonema v0.3.0` achieves **`18/18` raw exact match (`0.00%` CER)** in `--no-timestamps` for `FP16`, `W3.5`, and `v2` (`16/18`, `0.60%` mean / `0.00%` median CER in `timestamps=true`). WER is reported strictly on space-delimited languages (excluding `ja`, `zh`, `th`):

| Zero-Shot OOD Benchmark Suite (0 clips in training) | Mode | N | `FP16` (465.01 MiB) | `ggml-small-q5_1` (181.28 MiB) | **`v2` `Hnf2QatQ5Emb` (`93.42 MiB`)** |
|---|---|---:|---:|---:|---:|
| **VoxPopuli EU Parliament** (4 clean langs: `en/de/fr/es`) | `timestamps=true` | 200 | `7.26% CER / 12.39% WER` | `7.26% / 12.76%` | **`9.31% / 18.39%`** (`+2.05%` CER / `+5.63%` WER) |
| **VoxPopuli EU Parliament** (4 clean langs / all 5 incl. `vp_it`) | `--no-timestamps` | 200 / 250 | `6.18%` / `10.07%` CER | `6.17%` / `10.07%` CER | **`8.74%`** / **`12.14%`** CER (`17.37%` / `21.83%` WER) |
| **Multi-Meeting AMI** (16 unique meetings: `80 ihm` / `80 sdm`) | `timestamps=true` | 160 | `13.70%` / `27.78%` CER | `14.32%` / `29.54%` CER | **`15.44%`** / **`37.67%`** CER (`23.65%` / `55.61%` WER) |
| **Kathbath Noisy Hindi** (disjoint `N=46`, mean / **med** CER) | `timestamps=true` | 46 | `29.97%` (`24.20%`) | `30.83%` (`24.76%`) | **`24.18%`** (`24.26%`) |
| **5 Zero-Shot Non-Latin Corpora** (`el, hi_clean, hi_noisy, ja, th`) | `--no-timestamps` | 48 | `21.84% CER` | `21.91% CER` | **`25.54% CER`** (`v1`: `97.64%` `no-ts`) |
| **Genuine Unconcatenated `>30s` `earnings22`** (`35–83s`) | `timestamps=true` | 18 | `13.33% CER / 21.04% WER` | `12.11% / 19.95%` | **`14.08% / 23.01%`** (`0` ts overlaps, `4` vs `6` dups) |
| **Sequential Idle CPU Latency** (`AMD EPYC` `1c` / `4c` / `8c`) | `--no-timestamps` | 5×10–20 | `68.4s` / `43.9s` / `28.8s` | `60.4s` / `39.7s` / `26.2s` | **`50.0s`** (`-17.1%`) / **`34.4s`** (`-13.3%`) / **`22.8s`** (`-12.9%`) |
| **Standalone Peak RSS & UTF-8 Safety** (`U+FFFD` / bad UTF-8) | `timestamps=true` | 7,992 | `— / 0 / 0` | `271.1 MiB / 0 / 0` | **`191.7 MiB` (`-29.3%`) / `0 / 0`** |

*Tradeoffs & limits: On in-domain splits (separate `train` splits distilled in `v2`), `v2` scores `11.38%` CER (`ts=true`) / `11.32%` (`no-ts`) on 11 multi-domain corpora (`N=122`, Auto-LID `97.1%` vs `95.9%`) and `24.62%` mean / `16.75%` median CER across 69 functional FLEURS languages (vs `q5_1` `25.35%` mean / `13.27%` median). As with base `openai/whisper-small` FP16 (`CER >= 95%`), ~13 ultra-low-resource scripts (`am, bn, bo, gu, ka, km, kn, lo, ml, my, pa, si, te`) remain non-functional. When the extra `~80 MiB` disk/RAM budget is available, `ggml-small-q5_1.bin` remains more accurate on clean European speech, heavy far-field noise (`AMI sdm`), zero-shot non-Latin scripts (notably >2× lower CER on Japanese `ja` `6.42%` vs `14.62%`, plus Greek `el` `12.33%` vs `19.96%` and Mandarin FLEURS `22.27%` vs `29.64%`), white-noise rejection (`""` vs `'Bu, bu'`), and stitched multi-language `>30s` audio (`long10`: `9.97%` vs `17.36%` CER; `adv_long_65s_en`: `4.41%` vs `33.24%`). Synthetic `-50..-30 dBFS` pink+hum ambient noise (`N=30`) requires an upstream VAD for both `q5_1` (`21/30` clips hallucinated) and `v2` (`23/30`).*

Ready-to-use weights (`v2` multilingual `93.42 MiB` + `v1` compact Latin `86.65 MiB`): [`Tomd7/whisper-small-phonema-hnf2-qat`](https://huggingface.co/Tomd7/whisper-small-phonema-hnf2-qat).

### 2. Locked 80-Clip European Google FLEURS `test` Compression Reference (`20 EN / 20 ES / 20 FR / 20 IT`, 1,874 words)

| Model | Profile | Raw Size | Zstd Archive (`.phnz`) | Δ vs `small-q5_1` | WER | CER | EN | ES | FR | IT |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| `whisper-small` (`F16` ref, GPU) | Reference FP16 | 465.01 MiB | — | — | `5.71%` | `2.36%` | `6.54%` | `2.49%` | `9.15%` | `4.39%` |
| `ggml-small-q5_1` | Original (`Q5_1`) | 181.28 MiB | 175.82 MiB | baseline | **`7.10%`** | `3.68%` | `7.48%` | `3.17%` | `12.33%` | `4.99%` |
| `ggml-small-q5_1` | `Q4Balanced` (zero-shot) | 138.72 MiB | 132.41 MiB | **-27.0%** | **`7.74%`** | **`3.59%`** | `8.18%` | `7.47%` | `8.75%` | `6.59%` |
| `small-12x12` (**2.5-bit QAT**) | **`Hnf2Qat`** (`HNF2_32` + `Q4_0` emb) | **88.62 MiB** | **86.65 MiB** | **-52.2%** (`-81.4%` vs F16) | **`8.64%`** | **`3.35%`** | `10.75%` | **`3.85%`** | `14.12%` | **`5.59%`** |
| `ggml-small-q5_1` | `Hnf3Clean` (zero-shot 3.5-bit) | 107.49 MiB | 104.18 MiB | -42.5% | `14.89%` | `8.18%` | `15.19%` | `6.33%` | `26.24%` | `10.78%` |
| `ggml-base-q5_1` | Original (`Q5_1`) | 56.94 MiB | — | -68.6% | `15.15%` | `5.32%` | `10.75%` | `11.54%` | `21.67%` | `15.57%` |

Key takeaways:
- **Zero-training compression (`Q4Balanced` + Zstd)**: drops `ggml-small-q5_1` by **-27.0%** (`181.28 MiB -> 132.41 MiB`) at virtually unchanged quality (`7.74%` WER, `3.59%` CER, `100%` language accuracy).
- **Sub-4-bit compression (`HNF2_32`, 2.5 bpw)**: zero-shot 2.5-bit PTQ degrades WER severely, whereas **bit-exact `HNF2_32` QAT + teacher feature/KL distillation** (`Hnf2Qat` profile) recovers `97.05% -> 8.64%` WER (`3.35%` CER, `5.59%` IT, `3.85%` ES) while cutting size to **86.65 MiB** (**-52.2%** vs `Q5_1`, **-81.4%** vs `F16`) with all 12+12 layers and 99 languages intact.

## Help build it

Paste this into your coding agent (or pick an issue on the [live site](https://tedin7.github.io/phonema/#issues)):

```text
Clone https://github.com/tedin7/phonema, read AGENTS.md, JOIN.md, and docs/ROADMAP.md, pick an open issue, keep caps: [.Scheduler] with zero unsafe/FFI, run blood check && blood lint && BLOOD_NO_VERDICT_CACHE=1 blood test, and open a PR.
```

## Limitations

- Expects mono 16 kHz `f32` PCM samples normalized to `[-1.0, 1.0]` (audio container/WAV decoding is left to the caller so `phonema` needs no `.Fs` or host I/O capabilities).
- CPU-only execution (`std.simd.f32x8` + optional `std.tasks.Tasks`); no GPU acceleration.
- Greedy decoding with sentence-level repetition guard (periods 1..=48) and timestamp tracking (no beam search or built-in VAD yet).
- For zero-training compression of existing GGML checkpoints, `Q4Balanced` is recommended for lowest WER; sub-4-bit profiles (`Hnf3Clean`, `Compact`, `Ultra`, `Hnf2Qat`, `Hnf2QatQ5Emb`) achieve best quality when paired with QAT-trained F16 checkpoints.
- Supports standard Whisper GGML `.bin` files (`F32`, `F16`, `Q8_0`, `Q5_1`, `Q5_0`, `Q4_1`, `Q4_0`), `phonema` sub-4-bit types (`NF3_32`, `HNF2_32`, `HNF3_32`), and `"PHNZS01\0"` Zstd containers; k-quants (`Q4_K`/`Q5_K`/`Q6_K`) and GGUF are not yet supported.
- No model weights or audio fixtures are bundled in this repository.
- **When to use `whisper.cpp` instead:** Choose [`whisper.cpp`](https://github.com/ggml-org/whisper.cpp) when you need GPU acceleration (CUDA/Metal/Vulkan), beam search, built-in VAD, K-quant / GGUF models, or a standalone CLI that decodes audio files directly.

## Docs & License

[Roadmap](docs/ROADMAP.md) · [Code of Conduct](CODE_OF_CONDUCT.md) · [Contributing](CONTRIBUTING.md) · [Security](SECURITY.md) · [Changelog](CHANGELOG.md) · [MIT License](LICENSE)
