# Agent Contract (`openvein`)

Instructions for coding agents working in this repository. Load [`skills/openvein/SKILL.md`](skills/openvein/SKILL.md) for the full agent playbook, and see [CONTRIBUTING.md](CONTRIBUTING.md) for human PR workflow.

## Build & Verify Commands

Toolchain: Blood version pinned in [`blood-toolchain.toml`](blood-toolchain.toml) + Clang 16+.

```sh
blood check && blood test
blood build openvein.cli.main --dev -o .cache/openvein
.cache/openvein doctor --json
clot check . --strict && clot secrets .
```

## Non-Negotiable Invariants

1. **Layer 2 scope (`Apache-2.0`).** `openvein` serves commercial apps and local/BYO API-key models only. Import primitives from [`bloodkit`](https://github.com/henriquemeireles7/bloodkit); never import `spine`, apps, or subscription CLI drivers in `bloodbot`.
2. **Pure zero-I/O core.** `openvein.core` must stay `caps: []` with zero filesystem, process, or network capabilities.
3. **JSON & exit-code contract.** `--json` commands emit one valid JSON document on stdout (`0` clean, `1` runtime/domain failure, `2` usage/argument error with `usage` hint on stderr). Never emit ANSI escapes or interactive prompts.
4. **Zero-secret rule.** Never commit, log, or echo API keys, vault passphrases (`OPENVEIN_VAULT_PASSPHRASE`), or raw credentials; pass all error/log/trace output through `bloodkit.vault.redact_secrets`.
5. **Zero-spend tests & fail-closed boundaries.** Unit and CLI tests must run offline (`--provider mock`, `$0` spend). Never weaken workspace-jail, approval-resume, or local-only batch guards.

## Commits & Pull Requests

- Use Conventional Commits (`feat:`, `fix:`, `perf:`, `refactor:`, `docs:`, `test:`, `chore:`).
- Add a deterministic offline regression test for every bug fix before opening a fork PR.
