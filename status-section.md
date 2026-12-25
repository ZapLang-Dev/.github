<!-- Replace the live org profile "## Status (honest)" section (stale v2.11.19,
     fetched 2026-12-25) with this section; keep "Community update (v2.12)"
     below it, or fold its SDK/issues lines in and delete that heading. -->
## Status (honest)

- **v2.12.0 — B4 acceptance contract certified, re-earned under the Zepa
  name**: full-evidence CI #1231 on master `32e80f9` (2026-12-25) passed
  20/20 jobs (0 failed / 0 cancelled / 0 skipped), including B4 Platform
  Evidence on Linux, Windows, and macOS. First earned under the former Zap
  name (v2.11.19). VM 66/66 opcodes, 31/31 builtins, 1,263 lowering
  fixtures in CI. Announcement:
  https://github.com/hidecard/zepa/discussions/47

- **Native binary assets published** for v2.12.0 (18 assets: Linux x86_64 /
  Windows x86_64 / macOS ARM64 archives with SHA-256 checksums, detached
  signatures, manifest and signed provenance; no macOS x64 archive).
  Clean-machine Linux verification passed 2026-12-24.

- **SDKs v0.2.0 live** — npm `@zepalang/sdk`, PyPI `zepa-sdk`, crates.io
  `zepa-sdk`, Go module `github.com/ZepaLang-Dev/zepa-sdk-go`. They wrap
  the `zepa` CLI and do not bundle the binary; install Zepa v2.12.0 first.

- The shipped CLI is still the Rust reference (`self_hosted=false`); Zepa
  building itself entirely is the next stage.

- Parser, type inference, typed IR, and diagnostics are being generalized
  beyond the certified corpus — conformance gates are landing step by step.

We say exactly what is proven and what is not. No inflated claims.
