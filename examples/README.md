# `openvein` Examples

Every example in this directory runs **offline at `$0` spend** using the built-in `mock` provider before you switch to local models (`ollama`, `llama.cpp`, `lmstudio`, `mlx`, `sglang`) or vault-backed cloud keys.

## Index

| Path | What it demonstrates | Run it |
|---|---|---|
| [`quickstart/README.md`](quickstart/README.md) | End-to-end 60-second CLI walkthrough, read-only Pi agent smoke, local Ollama/`llama.cpp`, BYO vault preflight, and `package.blood` library imports | Follow step-by-step |
| [`openvein.toml`](openvein.toml) | Gateway & guardrail config with `mock` control/candidate providers, 60s response cache, `local_only = true`, and 80/20 weighted variants | `.cache/openvein config validate examples/openvein.toml` |
| [`eval_mock.toml`](eval_mock.toml) | Two-variant offline evaluation suite (`baseline` vs `candidate`) enforcing `min_pass_rate = 1.0` and `max_cost_micros = 0` | `.cache/openvein eval --config examples/eval_mock.toml --json` |
| [`eval_cases.toml`](eval_cases.toml) | 20-case deterministic assertion dataset (`contains`, `regex`, `not_contains`, `no_secret_leak`, `max_cost_micros`) referenced by `eval_mock.toml` | Referenced by `eval_mock.toml` |

## Build the Dev CLI Once

```sh
mkdir -p .cache
blood build openvein.cli.main --dev -o .cache/openvein
.cache/openvein doctor --json
```
