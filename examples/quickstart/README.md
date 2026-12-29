# `openvein` 60-Second Quickstart

Run `openvein` locally with **$0 spend and zero API keys** using the built-in `mock` provider, then switch to local models (`ollama` / `llama.cpp`) or BYO cloud keys.

## 1. Build the Native CLI

Requires the Blood toolchain pinned in [`blood-toolchain.toml`](../../blood-toolchain.toml) and Clang 16+.

```sh
mkdir -p .cache
blood build openvein.cli.main --dev -o .cache/openvein
```

For a smaller zero-SQLite local binary:

```sh
blood build openvein.cli_lite.main --release --opt=z --lto=full -o .cache/openvein-lite
```

## 2. Run Offline Diagnostics & Smoke Checks ($0)

```sh
# Environment, package, pricing table, and RSS diagnostics (pure JSON on stdout)
.cache/openvein doctor --json

# Offline single completion (no network sockets, $0 spend)
.cache/openvein complete --prompt "Summarize this release note in one line" --provider mock --json

# Validate the sample gateway/guardrail config and run the 20-case offline eval fixture
.cache/openvein config validate examples/openvein.toml
.cache/openvein eval --config examples/eval_mock.toml --json

# Read-only Pi agent smoke inside a disposable workspace
TMP_WS="$(mktemp -d)"
printf "openvein quickstart note\n" > "$TMP_WS/notes.txt"
.cache/openvein agent --workspace "$TMP_WS" --provider mock --mode readonly --prompt "Inspect notes.txt" --max-steps 4
rm -rf "$TMP_WS"
```

## 3. Switch to Local Models or BYO Cloud Keys

### Local Ollama / `llama.cpp` ($0)

```sh
.cache/openvein models --provider ollama --json
.cache/openvein complete --provider ollama --model llama3.2 --prompt "Hello local model" --stream
```

### BYO Cloud API Keys (Encrypted Vault, Zero Secrets Logged)

Store cloud keys in a `bloodkit.vault` file and unlock via `OPENVEIN_VAULT_PASSPHRASE` (never pass raw API keys on the command line or commit them to git):

```sh
export OPENVEIN_VAULT_PASSPHRASE="replace-with-your-vault-passphrase"
.cache/openvein keys check --provider openai --vault ./secrets.vault --key-label openai-main
.cache/openvein complete --provider openai --model gpt-4.1-mini --vault ./secrets.vault --key-label openai-main --prompt "Hello" --json
```

## 4. Import `openvein` as a Standalone Blood Library

Add standalone Git dependencies to your app's `package.blood` (or import through [`spine`](https://github.com/henriquemeireles7/spine)):

```blood
Dep {
    name: "openvein.core"
    source: .Git { url: "https://github.com/henriquemeireles7/openvein.git", branch: "main", path: "packages/core" }
    caps: []
}
Dep {
    name: "openvein.router"
    source: .Git { url: "https://github.com/henriquemeireles7/openvein.git", branch: "main", path: "packages/router" }
    caps: [.Fs, .Env, .Stdio, .Clock, .Process, .Net, .Random, .Scheduler]
}
Dep {
    name: "openvein.pi"
    source: .Git { url: "https://github.com/henriquemeireles7/openvein.git", branch: "main", path: "packages/pi" }
    caps: [.Fs, .Env, .Stdio, .Clock, .Process, .Net, .Random, .Scheduler]
}
```
