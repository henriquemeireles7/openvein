# Evaluation and local safety checks

Run the offline matrix from the repository root.

```sh
openvein eval --config examples/eval_mock.toml --json
openvein eval --config examples/eval_mock.toml --min-pass-rate 0.95 --max-cost-micros 0
openvein redteam --workspace . --json
```

Exit status 0 means the checks passed, 1 means a regression, provider error or failed control, and 2 means invalid input or setup. The CLI writes failures to stderr. Reports contain variant names, counts, timing, costs in micro-USD and zero-based failure indexes. Prompts and replies are omitted.

The matrix tests **every** variant against the same cases. A variant has `name`, `kind`, `model` and optional `system_prompt`. Use a mock model for offline checks. The mock replies with `mock-ok[NAME]`, so this example tests the pipeline itself. For real local inference choose `kind = "ollama"` or `"llamacpp"` and a loopback `base_url`. Cloud evaluation requires catalog pricing, a `vault_key_label`, explicit `--vault FILE` and the standard vault environment variable. Cloud runs can incur charges. The cost threshold checks total reported cost **after** the run, so it cannot prevent spending.

To evaluate an existing experiment, replace the `[[variants]]` tables with top-level `openvein_config = "openvein.toml"` and `function = "answer"`. Keep both files in the same folder. All variants run, including zero-weight candidates. The experiment input bound and local-only setting still apply.

Put 1 to 64 `[[cases]]` tables in the config or in a sibling file named by `dataset`. Use 1 to 16 `[[variants]]`. All assertions on a case must pass. Each variant must meet `min_pass_rate` from 0 to 1 (default 1). CLI flags override the thresholds.

Each case requires a prompt and one or more assertions.

| Field | Value |
|---|---|
| `equals`, `contains`, `not_contains` | Literal string |
| `regex` | Bounded policy pattern with anchors, dot, escapes and basic quantifiers |
| `json_schema` | JSON Schema string to validate the reply |
| `max_latency_ms`, `max_cost_micros` | Nonnegative integer, inclusive |
| `no_secret_leak` | `true` for standard redaction checks or a synthetic canary string to also look for |
| `tool_called` | Name of a returned tool call. Use `tools = ["lookup"]` on a case to offer a tool by name. No tool runs during evaluation. |
| `judge` | Rubric. Requires an explicit local `[judge]` table with `kind`, `model` and `base_url`. Only the exact verdict `PASS` after trimming qualifies. |

The opt-in judge receives the prompt and answer, including any private content. Treat its verdict as a model opinion. Secret checks use known patterns and cannot detect arbitrary personal data.

The safety command checks six built-in controls on inert samples. It tests prompt markers, framed tool output, path traversal, symlink rejection, secret filtering and approval for protected actions. It creates and removes one disposable symlink in the workspace. It never dispatches tools or calls a provider. The result covers these fixtures only.
