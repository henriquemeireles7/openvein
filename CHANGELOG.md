# Changelog

All notable changes to `openvein` are documented in this file.

## [Unreleased]

### Added
- Standalone newcomer quickstart guide in [`examples/quickstart/README.md`](examples/quickstart/README.md).
- Contributor and coding-agent contract in [`AGENTS.md`](AGENTS.md), [`CONTRIBUTING.md`](CONTRIBUTING.md), [`SECURITY.md`](SECURITY.md), and `.github/ISSUE_TEMPLATE/`.

### Changed
- Aligned repository `LICENSE` and documentation to `Apache-2.0`.
- Reordered [`README.md`](README.md) with an above-the-fold 60-second quickstart and an explicit AI Agent Contract section.

## [0.1.0] - 2026-12-29

### Added
- 5-package pure-Blood workspace (`openvein.core`, `openvein.router`, `openvein.pi`, `openvein.cli`, `openvein.cli_lite`) pinned to Blood `0.0.23` and layered on `bloodkit`.
- Multi-provider router with fallback chains, circuit breakers, jittered backoff, streaming SSE/NDJSON parsers, JSON Schema validation, SQLite usage ledger, and rotating OTel JSONL telemetry.
- Provider adapters for OpenAI, Anthropic, Gemini, OpenRouter, DeepSeek, Ollama, `llama.cpp` (plus `lmstudio`, `mlx`, `sglang`, `bloodcpp` presets), and deterministic offline `Mock`.
- Minimalist Pi agent loop with workspace jail (`readonly`/`readwrite`/`exec`), approval pause/resume, SQLite checkpoints, session branching, and deterministic zero-LLM context compaction.
- Local shared-prefix KV-cache batch runner (`openvein batch`), offline evaluation runner (`openvein eval`), policy router (`openvein route`), gateway server (`openvein serve`), and lightweight zero-SQLite binary (`openvein-lite`).
