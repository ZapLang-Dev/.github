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
| Find packages | [zepa-packages](https://github.com/ZepaLang-Dev/zepa-packages) |
| Editor highlighting / grammar | [zepa-grammar](https://github.com/ZepaLang-Dev/zepa-grammar) |
| Get Zepa support in VS Code | [ZepaLang for VS Code (Marketplace)](https://marketplace.visualstudio.com/items?itemName=ArkarYan.zaplang-support) |
| Language source + releases | [hidecard/zepa](https://github.com/hidecard/zepa) |

## Hello, Zepa

```zepa
fn main():
    say "Hello, Zepa!"
```

## Status (honest)

- **v2.11.19 — B4 acceptance contract certified**: genuine Zepa-produced seed evidence passed on Linux, Windows, and macOS; VM 66/66 opcodes, 31/31 builtins, 1,263 lowering fixtures in CI.
- **Native binary assets published** for v2.11.19 (Linux x86_64 / Windows x86_64 / macOS ARM64, with SHA-256 checksums, signatures, and provenance; no macOS x64 archive). Clean-machine install verification is still pending.
- The shipped CLI is still the Rust reference (`self_hosted=false`); Zepa building itself entirely is the next stage.
- Parser, type inference, typed IR, and diagnostics are being generalized beyond the certified corpus — conformance gates are landing step by step.

We say exactly what is proven and what is not. No inflated claims.

## Get involved

- 💬 Ask questions and share what you built in **Discussions**
- 🌱 Pick a **good first issue** — docs, samples, and tests are perfect first contributions
- 📚 Improve the EN/MM lessons in ZEPA-Docs
- 🧪 Add a sample project to zepa-samples
- 🐛 Report bugs with `zepa check --json` output attached

## Community rules

Be kind, be specific, show code. Myanmar and English are both welcome everywhere.


## Community update (v2.12)

- **Current release: Zepa v2.12.0.** The SDKs are v0.2.0 and wrap the `zepa` CLI — they do not bundle the binary, so install Zepa v2.12.0 first. SDK P0 gaps are still open; treat SDK examples as early and report what does not run.
- 🌱 **10 starter issues** labelled `good first issue` / `help wanted`: [hidecard/zepa issues #37–#46](https://github.com/hidecard/zepa/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22) — SDK quickstart, agent example, troubleshooting, native_hello test, Myanmar glossary, JSON loader, common mistakes, word-counter, VSCode guide, Go BinaryArgs.
- 🧩 YAML issue templates and a pull request template are now in [hidecard/zepa/.github](https://github.com/hidecard/zepa/tree/master/.github).
- 💬 Follow along in [Discussions](https://github.com/hidecard/zepa/discussions): roadmap (#28), welcome (#22), show and tell (#29).
