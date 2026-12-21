# ZapLang ⚡

**Build boldly. Learn clearly.**

Zap is a simple AI-native programming language for writing, checking, and safely running AI-agent and backend applications — and building them as native binaries.

> မြန်မာလို: Zap သည် AI agent နှင့် backend application များကို ရိုးရိုးရှင်းရှင်း ရေးသား၊ စစ်ဆေး၊ လုံခြုံစွာ run ပြီး native binary အဖြစ် ထုတ်နိုင်ရန် ဖန်တီးထားသော language ဖြစ်သည်။

## Start here

| I want to… | Go to |
|---|---|
| Learn Zap step by step (EN/MM lessons) | [ZAP-Docs](https://github.com/ZapLang-Dev/ZAP-Docs) |
| See real sample programs | [zap-samples](https://github.com/ZapLang-Dev/zap-samples) |
| Start an API project | [zap-starter](https://github.com/ZapLang-Dev/zap-starter) |
| Find packages | [zap-packages](https://github.com/ZapLang-Dev/zap-packages) |
| Editor highlighting / grammar | [zap-grammar](https://github.com/ZapLang-Dev/zap-grammar) |
| Get Zap support in VS Code | [ZapLang for VS Code (Marketplace)](https://marketplace.visualstudio.com/items?itemName=ArkarYan.zaplang-support) |
| Language source + releases | [hidecard/zap](https://github.com/hidecard/zap) |

## Hello, Zap

```zap
fn main():
    say "Hello, Zap!"
```

## Status (honest)

- **v2.11.19 — B4 acceptance contract certified**: genuine Zap-produced seed evidence passed on Linux, Windows, and macOS; VM 66/66 opcodes, 31/31 builtins, 1,263 lowering fixtures in CI.
- **Native binary assets published** for v2.11.19 (Linux x86_64 / Windows x86_64 / macOS ARM64, with SHA-256 checksums, signatures, and provenance; no macOS x64 archive). Clean-machine install verification is still pending.
- The shipped CLI is still the Rust reference (`self_hosted=false`); Zap building itself entirely is the next stage.
- Parser, type inference, typed IR, and diagnostics are being generalized beyond the certified corpus — conformance gates are landing step by step.

We say exactly what is proven and what is not. No inflated claims.

## Get involved

- 💬 Ask questions and share what you built in **Discussions**
- 🌱 Pick a **good first issue** — docs, samples, and tests are perfect first contributions
- 📚 Improve the EN/MM lessons in ZAP-Docs
- 🧪 Add a sample project to zap-samples
- 🐛 Report bugs with `zap check --json` output attached

## Community rules

Be kind, be specific, show code. Myanmar and English are both welcome everywhere.
