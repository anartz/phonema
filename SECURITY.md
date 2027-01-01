# Security Policy

## Reporting a Vulnerability

Please report security issues privately via GitHub Security Advisories at:
<https://github.com/tedin7/phonema/security/advisories/new>

Do not open public issues for exploitable vulnerabilities (such as memory/integer-overflow crashes on crafted GGML or `"PHNZS01\0"` archive bytes).

## Security Model

- `phonema` declares `caps: [.Scheduler]` only — zero filesystem, network, process, environment, or FFI access.
- Zero `unsafe` code and zero external dependencies.
- Untrusted GGML model files and Zstd archives should still be validated through `load_model` / `decompress_model`, which return `phonema.Error` on malformed inputs.

## Supported Versions

Only the latest release (`v0.3.x`) receives security fixes.
