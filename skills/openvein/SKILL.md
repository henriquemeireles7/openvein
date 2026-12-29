---
name: openvein
description: Pure-Blood LLM router and minimalist Pi agent loop for commercial apps and local/BYO API-key models. Use for multi-provider routing, offline mock evals, local Ollama/llama.cpp calls, or vault-backed cloud calls—never to wrap or replace subscription CLIs in bloodbot.
---

# `openvein` Agent Skill

## When to Use

- Use `openvein` inside **commercial applications** (via [`spine`](https://github.com/henriquemeireles7/spine) or standalone packages `openvein.core`, `openvein.router`, `openvein.pi`) and for **local or BYO API-key models** (OpenAI, Anthropic, Gemini, OpenRouter, DeepSeek, Ollama, `llama.cpp`, `lmstudio`, `mlx`, `sglang`, `mock`).
- **Never** use `openvein` to replace or wrap subscription-native CLI drivers in [`bloodbot`](https://github.com/henriquemeireles7/bloodbot).

## Build Once & Verify ($0, Offline)

```sh
mkdir -p .cache
blood build openvein.cli.main --dev -o .cache/openvein

# 1. Runtime & pricing table diagnostics (pure JSON on stdout)
.cache/openvein doctor --json

# 2. Offline zero-socket completion ($0 spend)
.cache/openvein complete --prompt "Summarize this draft" --provider mock --json

# 3. Validate config & run the 20-case offline eval fixture ($0 spend)
.cache/openvein config validate examples/openvein.toml
.cache/openvein eval --config examples/eval_mock.toml --json
```

For lightweight local/zero-key workflows without SQLite or TOML config, build `openvein.cli_lite.main` (`-o .cache/openvein-lite`).

## Core Commands & Machine Contract

| Task | Command | Notes |
|---|---|---|
| Diagnostics | `openvein doctor --json` | Checks pinned `bloodkit` packages, price table count, Pi prompt size, RSS |
| Offline completion | `openvein complete --prompt "..." --provider mock --json` | Zero sockets, `$0` spend |
| Local model call | `openvein complete --provider ollama --model llama3.2 --prompt "..." --stream` | Loopback only (`ollama`, `llamacpp`, `lmstudio`, `mlx`, `sglang`) |
| Offline eval suite | `openvein eval --config examples/eval_mock.toml --json` | Fails with exit `1` if `min_pass_rate` or `max_cost_micros` is missed |
| Route planning | `openvein route --model auto:floor --target mock:mock-cheap --zdr` | Plans without opening cloud sockets (`--run` restricts to local/mock) |
| Sandboxed Pi agent | `openvein agent --workspace "$TMP_WS" --provider mock --mode readonly --prompt "..."` | Defaults to `--mode readonly` inside a fail-closed workspace jail |
| Vault key preflight | `openvein keys check --provider openai --vault ./secrets.vault --key-label openai-main` | Verifies encrypted vault key locally without calling the provider |
| Shell completions | `openvein completions bash\|zsh\|fish` | Prints completion script from live command list (`NO_COLOR=1` strips ANSI) |

- **Integrations & Schemas:** [`docs/INTEGRATIONS.md`](../../docs/INTEGRATIONS.md) · [`schemas/doctor.schema.json`](../../schemas/doctor.schema.json) · [`schemas/complete.schema.json`](../../schemas/complete.schema.json)

- **Stdout / stderr:** `--json` emits one valid JSON document on stdout with zero ANSI escapes or prompts. Errors emit `{"ok":false,"code":"...","error":"..."}` on stderr.
- **Exit codes:** `0` success, `1` runtime/provider/domain failure, `2` invalid CLI usage.
- **Scoped help:** Run `openvein --help` or `openvein <subcommand> --help` before guessing flags.

## BYO Cloud Vault & Security Rules

1. **Vault-only cloud credentials:** Read encrypted keys from a `bloodkit.vault` file unlocked via `OPENVEIN_VAULT_PASSPHRASE` (`--vault <file> --key-label <label>`). Never pass raw API keys on CLI flags, commit `.env`/`.vault` files, or echo secrets into stdout, stderr, traces, or OTel spans.
2. **`$0` test rule:** All unit tests, CI checks, and agent smoke tests MUST run offline (`--provider mock`, `$0` spend) or against local loopback servers. Never trigger paid cloud endpoints during automated verification.
3. **Fail-closed boundaries:** Keep `openvein.core` at `caps: []` (zero I/O). Never weaken workspace-jail (`--mode readonly` default), approval-resume, local-only batch, or `bloodkit.vault.redact_secrets` guards.

## Verification Checklist Before Hand-off

```sh
blood check && blood test && clot check . --strict && clot secrets .
```
