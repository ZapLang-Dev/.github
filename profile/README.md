# ZepaLang ⚡

**Build boldly. Learn clearly.**

Zepa is a simple AI-native programming language for writing, checking, and safely running AI-agent and backend applications — and building them as native binaries.

> မြန်မာလို: Zepa သည် AI agent နှင့် backend application များကို ရိုးရိုးရှင်းရှင်း ရေးသား၊ စစ်ဆေး၊ လုံခြုံစွာ run ပြီး native binary အဖြစ် ထုတ်နိုင်ရန် ဖန်တီးထားသော language ဖြစ်သည်။

## Start here

| I want to… | Go to |
|---|---|
| Learn Zepa step by step (EN/MM lessons) | [ZEPA-Docs](https://github.com/ZepaLang-Dev/Zepa-Docs) |
| Try Zepa in browser (playground/templates/registry; browser Playground runs the real Zepa evaluator compiled to WebAssembly (WASM compiler), subset fallback if WASM fails to load) | [Zepa Studio](https://zepalang-dev.github.io/zepa-studio/) ([repo](https://github.com/ZepaLang-Dev/zepa-studio)) |
| See real sample programs | [zepa-samples](https://github.com/ZepaLang-Dev/zepa-samples) |
| Start an API project | [zepa-starter](https://github.com/ZepaLang-Dev/zepa-starter) |
| Find packages | [zepa-packages](https://github.com/ZepaLang-Dev/zepa-packages) — registry live: `test` / `json` / `log` / `sqlite` / `jwt` 0.1.0 (sqlite/jwt live, need v2.13 binary) ([index](https://zepalang-dev.github.io/zepa-packages/index.json)) |
| Editor highlighting / grammar | [zepa-grammar](https://github.com/ZepaLang-Dev/zepa-grammar) |
| Get Zepa support in VS Code | [ZepaLang for VS Code (Marketplace)](https://marketplace.visualstudio.com/items?itemName=ArkarYan.zaplang-support) |
| Language source + releases | [hidecard/zepa](https://github.com/hidecard/zepa) |

## Hello, Zepa

```zepa
fn main():
    say "Hello, Zepa!"
```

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

- **Package registry live (2026-12-26)** — static index at
  https://zepalang-dev.github.io/zepa-packages/index.json
  with official packages (5) `test` / `json` / `log` / `sqlite` / `jwt` 0.1.0 (sqlite/jwt live, need v2.13 binary) (zero
  permissions, zero dependencies, SHA-256-checksummed; validate workflow
  green). Index is checksum-verified; maintainer signing
  (`index.json.asc`) is pending, so signature verification is not claimed.
  CLI `zepa search`/`info`/`add`/`remove`/`clean`/`publish --dry-run`
  batch is **now on master** (mega-2, `612cab0`), but **not in the released v2.12.0 binary yet** — a next release is needed. Also on master in `612cab0`: type inference, diagnostics parity, guest SQLite `db_*` builtins, and crypto `sha256`/`hmac`/`base64url` builtins (also not in v2.12.0).

- **Community:** good-first issues #37–#46 refreshed and batch #49–#58
  opened in hidecard/zepa; roadmap update in Discussion #28.

- The shipped CLI is still the Rust reference (`self_hosted=false`); Zepa
  building itself entirely is the next stage.

- Parser, type inference, typed IR, and diagnostics are being generalized
  beyond the certified corpus — conformance gates are landing step by step.

We say exactly what is proven and what is not. No inflated claims.

## Get involved

- 💬 Ask questions and share what you built in **Discussions**
- 🌱 Pick a **good first issue** (#37–#46, #49–#58 in hidecard/zepa) — docs, samples, and tests are perfect first contributions
- 📚 Improve the EN/MM lessons in ZEPA-Docs
- 🧪 Add a sample project to zepa-samples
- 🐛 Report bugs with `zepa check --json` output attached

## Community rules

Be kind, be specific, show code. Myanmar and English are both welcome everywhere.
