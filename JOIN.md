# Join `phonema` (for Humans & Coding Agents)

`phonema` is a **100% pure-Blood Whisper GGML speech-to-text inference engine and sub-4-bit model compressor** (`caps: [.Scheduler]`, zero host I/O, zero FFI, zero `unsafe`, zero external dependencies, Blood `0.0.28`).

This page gets a human contributor or coding agent (Claude Code, Codex, Antigravity, Cursor, OpenCode) from clone to a passing PR in minutes.

## Pick a Task

Open issues are scoped to be self-contained and verified purely with unit tests (no bundled weights or audio fixtures required):

- [`good first issue`](https://github.com/tedin7/phonema/labels/good%20first%20issue): `#3` (`avg_logprob` / `no_speech_prob`), `#4` (PCM16 / WAV-in-memory helpers), `#5` (`extra_suppress_tokens`)
- [`help wanted`](https://github.com/tedin7/phonema/labels/help%20wanted): `#6` (K-quant `Q4_K`/`Q5_K`/`Q6_K` kernels), `#7` (optional beam search), `#8` (streaming chunk/segment callbacks)
- Bigger picture: [`docs/ROADMAP.md`](docs/ROADMAP.md)

## Quick Prompt for a Coding Agent

Paste this into your coding agent inside a fresh fork or clone of `tedin7/phonema`:

```text
You are contributing to tedin7/phonema (pure-Blood Whisper GGML STT engine).
Read README.md, CONTRIBUTING.md, docs/ROADMAP.md, and package.blood first.

Hard constraints:
- Keep Blood toolchain 0.0.28 and `caps: [.Scheduler]` only (no .Fs, .Net, .Process, .Env, no FFI, no unsafe, no external deps).
- Sequential entry points must require zero services; only `*_par` entry points may require `std.tasks.Tasks`.
- Do NOT commit model weights or audio binaries; test with synthetic tensors/bytes in `phonema_tests.blood`.

Task:
1. Pick open issue #<NUMBER> from https://github.com/tedin7/phonema/issues/<NUMBER> (or check `gh issue list -R tedin7/phonema`).
2. Create a focused branch (`feat/<short-name>` or `fix/<short-name>`).
3. Implement the minimal change and add regression tests in `phonema_tests.blood`.
4. Verify locally:
   blood check && blood lint && BLOOD_NO_VERDICT_CACHE=1 blood test
   (Use `blood test --dev` while iterating, then run all 3 commands above once before pushing.)
5. Open a concise PR linking `Closes #<NUMBER>` and summarizing the test results.
```

## Fast Local Loop

```sh
git clone https://github.com/tedin7/phonema.git
cd phonema
blood --version                  # expect 0.0.28
blood check --all-errors         # fast batch type/ownership check
blood test --dev                 # fast inner-loop test run
blood lint                       # must report 0 lint findings
BLOOD_NO_VERDICT_CACHE=1 blood test  # exact CI verification command
```

## Before Opening a PR

- One logical change per PR (K-quants `#6` can be split into 1 PR per format: `Q4_K`, `Q5_K`, `Q6_K`).
- `blood check && blood lint && BLOOD_NO_VERDICT_CACHE=1 blood test` exits `0`.
- `package.blood` still declares `caps: [.Scheduler]` with zero external dependencies.
- See [`CONTRIBUTING.md`](CONTRIBUTING.md) for the full module map and conventions.
