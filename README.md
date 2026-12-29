<!-- standalone-oss-split: henriquemeireles7/openvein (Apache-2.0) from getzenyOS -->
<div align="center">

<img src="assets/openvein-logo.svg" alt="openvein" width="240">

<p><strong>Pure-Blood LLM router and minimalist Pi-style agent loop for commercial apps and local/BYO API-key models.</strong></p>

<p>
  <a href="LICENSE"><img alt="License: Apache-2.0" src="https://img.shields.io/badge/license-Apache--2.0-18191b"></a>
  <a href="blood-toolchain.toml"><img alt="Blood 0.0.23" src="https://img.shields.io/badge/Blood-0.0.23-dc1f3a"></a>
  <img alt="Layer 2" src="https://img.shields.io/badge/layer-2%20engine-18191b">
  <img alt="Zero Telemetry" src="https://img.shields.io/badge/telemetry-zero-18191b">
</p>

<p>
  <a href="#quickstart">Quickstart</a> ·
  <a href="#examples">Examples</a> ·
  <a href="#architecture">Architecture</a> ·
  <a href="docs/INTEGRATIONS.md">Integrations</a> ·
  <a href="schemas/doctor.schema.json">Schemas</a> ·
  <a href="#agent-skill">Agent Skill</a> ·
  <a href="#contributing">Contributing</a>
</p>

<img src="assets/demo-animated.svg" alt="openvein animated LLM router and $0 offline eval demo" width="840">

</div>

> [!NOTE]
> **Status & Trust:** Pre-1.0 active engine pinned to Blood `0.0.23` (`Apache-2.0`) with **zero telemetry** and zero background phone-home. All tests and quickstart commands run offline at **`$0` spend** (`--provider mock`); cloud API keys stay inside encrypted `bloodkit.vault` files unlocked by `OPENVEIN_VAULT_PASSPHRASE` and are redacted from every log, error, and trace.

## Quickstart

Build the native CLI from source and run `$0` offline diagnostics, a zero-socket completion, and the bundled 20-case evaluation suite in under 60 seconds:

```sh
mkdir -p .cache
blood build openvein.cli.main --dev -o .cache/openvein

# 1. Verify runtime packages, pricing table, and RSS (pure JSON on stdout)
.cache/openvein doctor --json

# 2. Run an offline zero-socket completion ($0 spend)
.cache/openvein complete --prompt "Summarize this draft" --provider mock --json

# 3. Validate the example gateway config & run the 20-case offline eval fixture
.cache/openvein config validate examples/openvein.toml
.cache/openvein eval --config examples/eval_mock.toml --json
```

> **Scope Boundary:** `openvein` is strictly for commercial applications (via [`spine`](https://github.com/henriquemeireles7/spine) or standalone packages) and local/BYO API-key models (OpenAI, Anthropic, Gemini, OpenRouter, DeepSeek, Ollama, `llama.cpp`, `lmstudio`, `mlx`, `sglang`, `mock`). It never wraps or replaces subscription CLI drivers in [`bloodbot`](https://github.com/henriquemeireles7/bloodbot).

## Examples

### 1. Offline Completion & Deterministic JSON Output (`$0`)

```sh
.cache/openvein complete --prompt "Summarize this draft" --provider mock --json
```

Expected stdout (exit `0`, zero network sockets):

```json
{"ok":true,"provider":"mock","model":"mock-local","content":"mock(mock-local): Summarize this draft","input_tokens":5,"output_tokens":7,"cost_usd_micros":0,"latency_ms":0}
```

### 2. Two-Variant Offline Evaluation Suite (`$0`)

```sh
.cache/openvein eval --config examples/eval_mock.toml --json
```

Expected stdout (exit `0` when every variant clears `min_pass_rate = 1.0` and `max_cost_micros = 0`):

```json
{"variants":[{"variant":"baseline","passed":20,"errors":0,"total":20,"pass_rate":1.0,"p50_ms":0,"p95_ms":0,"cost_micros":0,"failures":[]},{"variant":"candidate","passed":20,"errors":0,"total":20,"pass_rate":1.0,"p50_ms":0,"p95_ms":0,"cost_micros":0,"failures":[]}],"cost_micros":0,"passed":40,"total":40,"pass_rate":1.0,"ok":true}
```

### 3. Pure-Blood Multi-Provider Router with Vault Keys & SQLite Ledger

Import `openvein.core` and `openvein.router` to route with OpenAI -> Anthropic -> local Ollama fallback, strict JSON Schema validation, and WAL-backed cost tracking:

```blood
namespace app.generation

pub fn generate_outline(vault_path: str, passphrase: str, brief: str) -> Result<str, str>
    needs { std.sys.Fs, std.sys.Env, std.sys.Process, std.sys.Net, std.sys.Clock, std.sys.Random }
{
    let router = openvein.router.Router.new(openvein.router.RouterConfig {
        targets: [
            openvein.core.RouteTarget { provider: .OpenAI, model: "gpt-4.1-mini", vault_key_label: "openai-main", max_retries: 2u32 },
            openvein.core.RouteTarget { provider: .Anthropic, model: "claude-sonnet-4-20250514", vault_key_label: "anthropic-main", max_retries: 1u32 },
            openvein.core.RouteTarget { provider: .Ollama, model: "llama3.2", base_url: "http://127.0.0.1:11434", max_retries: 0u32 },
        ],
        vault_path: vault_path,
        vault_passphrase: passphrase,
        circuit_failure_threshold: 3u32,
        circuit_recovery_ms: 30_000i64,
    })
    let req = openvein.core.CompletionRequest {
        model: "auto",
        messages: [
            openvein.core.msg_system("Return a concise outline strictly matching the JSON schema."),
            openvein.core.msg_user(brief),
        ],
        response_format: .JsonSchema {
            name: "outline_v1",
            schema_json: "{\"type\":\"object\",\"required\":[\"title\",\"scenes\"],\"properties\":{\"title\":{\"type\":\"string\"},\"scenes\":{\"type\":\"array\"}}}",
            strict: true,
        },
        max_tokens: 1024u32,
    }
    match openvein.router.Router.complete(mut router, req) {
        .Ok(resp) => .Ok(resp.content)
        .Err(e) => .Err("${openvein.core.provider_name(e.provider)}:${e.code}: ${e.message}")
    }
}
```

See [`examples/README.md`](examples/README.md) and [`examples/quickstart/README.md`](examples/quickstart/README.md) for the full standalone walkthrough, Pi agent sandboxing, local batch mode, and `package.blood` dependency blocks.

## Agent Skill

`openvein` ships a first-class AI agent skill at [`skills/openvein/SKILL.md`](skills/openvein/SKILL.md) plus a concise repo contract in [`AGENTS.md`](AGENTS.md) (`CLAUDE.md` imports `@AGENTS.md`).

**1-line prompt (paste into Claude Code, Codex, Gemini, or Cursor):**

```text
Read skills/openvein/SKILL.md, build .cache/openvein, run doctor --json, offline complete --provider mock --json, and eval --config examples/eval_mock.toml --json ($0 spend), and stop before touching any cloud API key or paid endpoint.
```

- **Deterministic JSON & exit codes:** `--json` emits one JSON document on stdout with zero ANSI escapes; errors emit `{"ok":false,"code":...,"error":...}` on stderr. Exit `0` success, `1` runtime/provider/domain failure, `2` invalid CLI usage.
- **Fail-closed defaults:** `agent` defaults to `--mode readonly` inside a strict workspace jail; `route` plans offline; `eval` and `bench` run at `$0` spend with `--provider mock`.

## Platform & Prerequisites

| Platform | Status | Requirements |
|---|---|---|
| macOS 15+ Apple Silicon (`arm64`) | Supported (source build) | Blood `0.0.23` (`blood-toolchain.toml`), Clang 16+, Git 2.30+ |
| Linux `x86-64` | Supported (source build) | Blood `0.0.23`, Clang 16+, glibc 2.28+, Git 2.30+ |
| Linux `arm64` (`aarch64`) | Supported (source build) | Blood `0.0.23`, Clang 16+, Git 2.30+ |
| Windows (`WSL2`) | Supported via Linux toolchain | WSL2 Ubuntu/Debian + Blood `0.0.23` + Clang 16+ |

Optional: local inference server (`ollama`, `llama.cpp`, `lmstudio`, `mlx_lm.server`, or `sglang`) for `$0` local models, or a `bloodkit.vault` file + `OPENVEIN_VAULT_PASSPHRASE` for BYO cloud API keys.

## Architecture

`openvein` sits at **Layer 2** directly on [`bloodkit`](https://github.com/henriquemeireles7/bloodkit) instead of rebuilding HTTP, resilience, encrypted secret storage, SQLite WAL, or OTel telemetry:

| Package | Caps | Role |
|---|---|---|
| `openvein.core` | `[]` (zero-I/O) | Pure types (`ProviderKind`, `CompletionRequest`, `CompletionResponse`, `ResponseFormat`, `ToolDef`, `ToolCall`), token/cost math, and JSON Schema structured output validator. |
| `openvein.router` | Host I/O | Multi-provider router with fallback chains, circuit breakers, jittered exponential backoff, byte-level O(N) SSE/NDJSON parsers, vault key resolution, secret redaction, SQLite usage ledger, and OTel JSONL telemetry. |
| `openvein.pi` | Host I/O | Minimalist Pi agent loop (~288-word system prompt), strict fail-closed workspace jail (`read`/`write`/`edit`/`exec`), `<tool_result>` trust-boundary framing, custom host tools, deterministic zero-LLM compaction, and hard step/token/cost ceilings. |
| `openvein.cli` | Host I/O | Full standalone native CLI (`doctor`, `complete`, `agent`, `eval`, `batch`, `route`, `serve`, `trace`, `bench`, `keys`, `config`). |
| `openvein.cli_lite` | Host I/O | Lightweight zero-SQLite/zero-TOML native CLI (`openvein-lite`, ~2.09 MiB stripped, ~3.1 MiB RSS) for local/zero-key workflows. |

### Provider Matrix

| Provider (`ProviderKind`) | Wire Protocol | Streaming | Default Base URL | Auth Mode | Built-in Pricing |
|---|---|---|---|---|---|
| `OpenAI` | OpenAI Chat Completions | SSE (`data:`) | `https://api.openai.com/v1` | Vault / API key | Yes (`gpt-4o`, `gpt-4.1`, `o3-mini`) |
| `Anthropic` | Anthropic Messages | SSE (`event:` + `data:`) | `https://api.anthropic.com/v1` | Vault / API key | Yes (`claude-sonnet-4`, `3-7`, `3-5-haiku`) |
| `Gemini` | Gemini `generateContent` | SSE (`data:`) | `https://generativelanguage.googleapis.com/v1beta` | Vault / API key | Yes (`gemini-2.5-pro/flash`, `2.0-flash`) |
| `OpenRouter` | OpenAI-compatible + Referer/Title | SSE (`data:`) | `https://openrouter.ai/api/v1` | Vault / API key | Fallback + custom override |
| `DeepSeek` | OpenAI-compatible + `reasoning_content` | SSE (`data:`) | `https://api.deepseek.com/v1` | Vault / API key | Yes (`deepseek-chat`, `deepseek-reasoner`) |
| `Ollama` | Native `/api/chat` | NDJSON | `http://127.0.0.1:11434` | Local (`$0`, no key) | `$0` |
| `LlamaCpp` | OpenAI-compatible `/chat/completions` | SSE (`data:`) | `http://127.0.0.1:8080/v1` | Local (`$0`, no key) | `$0` |
| `Mock` | In-process callback | In-process | `mock://local` | Offline (`$0`, no key) | `$0` |

Local presets (`lmstudio`, `mlx`, `sglang`) reuse the `LlamaCpp` wire on loopback ports (`1234`, `8080`, `30000`) and work with `complete`, `agent`, `models`, `ps`, and `batch`.

### CLI Reference & Guides

- [Gateway guide](docs/gateway.md) — virtual keys, response caching, sticky variants, and feedback.
- [Transport guide](docs/transport.md) — loopback reuse, key rotation, and the stdio tool bridge.
- [Request policy guide](docs/guardrails.md) — before/after checks, conditional routing, local hedging, and embedding cache isolation.
- [Evaluation guide](docs/evaluation.md), [Pi approvals](docs/pi-approvals.md), [Pi checkpoints](docs/pi-checkpoints.md), and [Pi sessions](docs/pi-sessions.md).

```sh
# Release binaries: full CLI (~6.26 MiB stripped) vs zero-SQLite openvein-lite (~2.09 MiB stripped)
blood build openvein.cli.main --release --opt=z --lto=full -o .cache/openvein
blood build openvein.cli_lite.main --release --opt=z --lto=full -o .cache/openvein-lite

# Common workflows
.cache/openvein models --provider ollama --json
.cache/openvein route --model auto:floor --target mock:mock-cheap --target openai:gpt-4o-mini --zdr
.cache/openvein batch --count 12 --concurrency 8 --lane gpu_metal --node local-node --json
.cache/openvein keys check --provider openai --vault ./secrets.vault --key-label openai-main
.cache/openvein bench --iters 200

# Shell completions (bash, zsh, fish) & NO_COLOR=1 support
eval "$(.cache/openvein completions bash)"
.cache/openvein completions zsh > ~/.zsh/completions/_openvein
.cache/openvein completions fish > ~/.config/fish/completions/openvein.fish
NO_COLOR=1 .cache/openvein doctor --json
```

## Troubleshooting & FAQ

- **Vault key check fails (`key_unavailable`):** Ensure `OPENVEIN_VAULT_PASSPHRASE` is exported and `--vault` / `--key-label` match an existing entry. Run `openvein keys check --provider <p> --vault <file> --key-label <label>` to verify locally without calling the cloud API.
- **Local provider connection refused:** `models`, `ps`, and local presets probe loopback only. Start the daemon (`ollama serve`, `lms server start`, or `llama-server`) or pass `--base-url http://127.0.0.1:<port>/v1`.
- **`--trace-db` rejected in `openvein-lite`:** `openvein-lite` strips SQLite/TOML by design (`~2.09 MiB`). Build `openvein.cli.main` when you need `--trace-db`, `serve`, `keys` admin, or `experiments`.
- **Why doesn't `openvein` wrap Claude/Codex/Gemini subscription CLIs?** Subscription CLI orchestration belongs in [`bloodbot`](https://github.com/henriquemeireles7/bloodbot). `openvein` strictly targets commercial app runtimes and local or BYO API-key inference.

## Repository Map

| Path | Purpose |
|---|---|
| [`packages/core/`](packages/core/package.blood) | Zero-I/O (`caps: []`) types, pricing math, and JSON Schema validator (`openvein.core`) |
| [`packages/router/`](packages/router/package.blood) | Multi-provider router, SSE/NDJSON parsers, vault keys, SQLite ledger, OTel sink (`openvein.router`) |
| [`packages/pi/`](packages/pi/package.blood) | Minimalist Pi agent loop, workspace jail, compaction, approvals (`openvein.pi`) |
| [`packages/cli/`](packages/cli/package.blood) | Full native CLI (`openvein.cli`) |
| [`packages/cli-lite/`](packages/cli-lite/package.blood) | Zero-SQLite/zero-TOML native CLI (`openvein.cli_lite`) |
| [`examples/`](examples/README.md) | Offline `$0` quickstart, gateway TOML, and 20-case eval fixture |
| [`docs/`](docs/gateway.md) | Guides for gateway, transport, guardrails, evaluation, and Pi sessions |
| [`docs/INTEGRATIONS.md`](docs/INTEGRATIONS.md) | Copy-paste setup for `spine`, Claude Code, Codex, Cursor, GitHub Actions, `clot`, and `bloodbot` |
| [`schemas/doctor.schema.json`](schemas/doctor.schema.json) | Draft 2020-12 JSON Schema for `openvein doctor --json` |
| [`schemas/complete.schema.json`](schemas/complete.schema.json) | Draft 2020-12 JSON Schema for `openvein complete --json` |
| [`skills/openvein/SKILL.md`](skills/openvein/SKILL.md) | AI coding agent skill & verification contract |
| [`workspace.blood`](workspace.blood) | Blood `0.0.23` workspace definition and capability grants |

## Blood Ecosystem (`Apache-2.0`)

| Layer | Repository | Role |
|---|---|---|
| Layer 0 | [`clot`](https://github.com/henriquemeireles7/clot) | Sub-100ms local gate, anti-cheat linter, secret scanner, issue board, and merge queue |
| Layer 1 | [`bloodkit`](https://github.com/henriquemeireles7/bloodkit) | Core runtime primitives: HTTP, SQLite WAL, MCP, Vault, Resilience, OTel, Proc, Browser, Visual |
| Layer 2 | [`bloodbot`](https://github.com/henriquemeireles7/bloodbot) | Subscription-native internal agent cockpit and 5-column Kanban fleet runner |
| Layer 2 | [`freewill`](https://github.com/henriquemeireles7/freewill) | Headless decision ledger, For-You ranking, CRM, Four-Stops money locks, and telemetry |
| Layer 2 | **[`openvein`](https://github.com/henriquemeireles7/openvein)** | **Pure-Blood LLM router and minimalist Pi agent loop for commercial apps and local models** |
| Layer 2 | [`hollyblood`](https://github.com/henriquemeireles7/hollyblood) | 100% headless video editing, BYO-key AI media generation, and 3D motion graphics engine |
| Layer 2 | [`bloodui`](https://github.com/henriquemeireles7/bloodui) | Headless & styled UI primitives, WCAG 2.2 AA themes, and static Website/Blog/Docs kit |
| Layer 2 | [`bloodflows`](https://github.com/henriquemeireles7/bloodflows) | Headless transactional workflow engine, 30 business blueprints, and SQLite/UI adapters |
| Layer 2 | [`bloodserver`](https://github.com/henriquemeireles7/bloodserver) | Self-hosted fleet control plane: distributed compute balancer, SSH deployer, storage cleaner |
| Layer 3 | [`spine`](https://github.com/henriquemeireles7/spine) | Opinionated single-binary full-stack Blood framework composing Layers 0–2 |

## Contributing

Contributions, benchmarks, and bug reports are welcome—run `blood check && blood test && clot check . --strict && clot secrets .` before opening a fork PR.

- **Guides:** [CONTRIBUTING.md](CONTRIBUTING.md) · [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) · [SECURITY.md](SECURITY.md) · [AGENTS.md](AGENTS.md) · [CHANGELOG.md](CHANGELOG.md)
- **License:** Apache License 2.0 — see [LICENSE](LICENSE).
