# Integrating `openvein`

Copy-paste recipes for wiring `openvein` (Pure-Blood LLM router and minimalist Pi agent loop) into [`spine`](https://github.com/henriquemeireles7/spine), Claude Code, Codex, Cursor, GitHub Actions, and sibling Blood repos (`clot`, `bloodbot`).

> **Schemas & Shell Completions:**
> - JSON Schemas: [`schemas/doctor.schema.json`](../schemas/doctor.schema.json) · [`schemas/complete.schema.json`](../schemas/complete.schema.json)
> - Shell Completions: `eval "$(openvein completions bash)"` · `openvein completions zsh` · `openvein completions fish`
> - ANSI-Free Output: set `NO_COLOR=1` in CI or scripts to guarantee zero ANSI escape codes.
> - Product docs: `https://openvein.getzeny.app`

---

## 1. `spine` (Layer 3 Full-Stack Framework)

Import `openvein.core`, `openvein.router`, and optionally `openvein.pi` inside your `spine` application's `package.blood` for commercial app inference and local models (OpenAI, Anthropic, Gemini, OpenRouter, DeepSeek, Ollama, `llama.cpp`, `lmstudio`, `mlx`, `sglang`, `mock`):

```blood
Package {
    name: "my_spine_ai_app"
    version: "0.1.0"
    entry: "my_spine_ai_app.main"
    toolchain: "0.0.23"
    caps: [.Fs, .Env, .Stdio, .Clock, .Process, .Net, .Random, .Scheduler, .Dns, .TlsRoots]
    deps: [
        Dep { name: "openvein.core", source: .Git { url: "https://github.com/henriquemeireles7/openvein.git", branch: "main", path: "packages/core" }, caps: [] }
        Dep { name: "openvein.router", source: .Git { url: "https://github.com/henriquemeireles7/openvein.git", branch: "main", path: "packages/router" }, caps: [.Fs, .Env, .Process, .Net, .Clock, .Dns, .Random, .TlsRoots] }
    ]
}
```

Or run `openvein serve` as a loopback OpenAI-compatible gateway for non-Blood services:

```sh
openvein serve --provider ollama --model llama3.2 --host 127.0.0.1 --port 14100
```

---

## 2. Claude Code (`CLAUDE.md` & `SKILL.md`)

Add to your repo's `CLAUDE.md`:

```markdown
## LLM Router & Evals (`openvein`)
- Read `skills/openvein/SKILL.md` before changing router, Pi agent, or CLI code.
- Run offline `$0` smoke checks first:
  `NO_COLOR=1 .cache/openvein doctor --json`
  `NO_COLOR=1 .cache/openvein complete --prompt "ping" --provider mock --json`
  `NO_COLOR=1 .cache/openvein eval --config examples/eval_mock.toml --json`
- Never call paid cloud APIs in automated tests; store BYO cloud keys only in encrypted `bloodkit.vault` files (`OPENVEIN_VAULT_PASSPHRASE`).
- Keep `openvein.core` strictly at `caps: []`.
```

---

## 3. Codex (`AGENTS.md`)

```markdown
## `openvein` Verification Contract
1. Build `.cache/openvein` (or zero-SQLite `.cache/openvein-lite`) and validate outputs against `schemas/doctor.schema.json` and `schemas/complete.schema.json`.
2. Run `blood check && blood test` across all 5 workspace packages (`core`, `router`, `pi`, `cli`, `cli-lite`).
3. Keep `openvein agent` defaulting to `--mode readonly` inside its workspace jail.
```

---

## 4. Cursor (`.cursor/rules/openvein.mdc`)

```markdown
---
description: openvein Pure-Blood LLM router, vault security, and $0 mock eval rules
globs: ["packages/**/*.blood", "examples/**/*.toml"]
alwaysApply: false
---

- Use `openvein.core` (`caps: []`) for pure types, cost math, and JSON Schema structured output checks.
- Always test router changes offline with `--provider mock` and `examples/eval_mock.toml` ($0 spend).
- Never pass raw API keys on CLI flags or log unredacted headers; route all cloud secrets through `bloodkit.vault`.
- Scope reminder: `openvein` is for commercial apps and local/BYO API-key inference only (never subscription CLI orchestration).
```

---

## 5. GitHub Actions (`.github/workflows/openvein-ci.yml`)

```yaml
name: openvein CI
on:
  push:
    branches: [main]
  pull_request:

jobs:
  check-and-eval:
    runs-on: ubuntu-latest
    env:
      NO_COLOR: "1"
    steps:
      - uses: actions/checkout@v4
      - name: Check, test, and build CLI
        run: |
          blood check
          blood test
          mkdir -p .cache
          blood build openvein.cli.main --dev -o .cache/openvein
      - name: Run $0 offline doctor, completion, eval & shell completions
        run: |
          .cache/openvein doctor --json
          .cache/openvein complete --prompt "CI smoke" --provider mock --json
          .cache/openvein eval --config examples/eval_mock.toml --json
          .cache/openvein completions bash > /dev/null
          .cache/openvein completions zsh > /dev/null
          .cache/openvein completions fish > /dev/null
```

---

## 6. Sibling Blood Repos (`clot` & `bloodbot`)

- **With [`clot`](https://github.com/henriquemeireles7/clot) (Layer 0):**
  Run `clot check . --strict --format json && clot secrets . --format json` to enforce zero skipped tests and zero leaked API keys in fixtures or TOML configs.
- **With [`bloodbot`](https://github.com/henriquemeireles7/bloodbot) (Layer 2):**
  Strict boundary: `bloodbot` handles subscription-native CLI agents (`claude`, `codex`, `gemini`) for internal engineering fleets; `openvein` strictly serves commercial apps (`spine`) and local/BYO API-key inference (`ollama`, `llama.cpp`, `mlx`, cloud APIs). Never wrap `bloodbot` subscription drivers inside `openvein`.
