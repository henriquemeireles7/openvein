# Request policies and local reuse

Policies default to off. To check a synthetic string locally, run `openvein guard --prompt '<|system|>'`. The output contains counts and timings. Exit 1 means blocked. Use only synthetic examples on the command line because shell history may record the argument.

## Request and response checks

```blood
let g = openvein.router.default_guardrails()
g.max_input_tokens = 4096u64
g.max_output_tokens = 1024u64
g.before.push(openvein.router.GuardrailRule {
    check: .RegexDeny, pattern: "^internal\\s+", action: .Block,
})
let router = openvein.router.Router.new(openvein.router.RouterConfig {
    targets: targets.clone(),
    guardrails: move g,
})
```

The default rules block known control delimiters and redact recognized secrets and email addresses. Rules run in order, independently on each message, text part, tool argument object, answer and reasoning text. Redaction of tool arguments rejects the call to preserve JSON. Allow rules require a match. Deny rules trigger on a match. Redaction replaces the whole field for a regex or delimiter match. A warning records an event and allows the text through. Inspect `router.guard_events` after the call for at most 64 events containing stage, rule index, action and check. Output policies delay stream delivery until a successful check. Input and output limits use token estimates and the output limit also caps the request's declared maximum.

Patterns operate on UTF-8 bytes and support literals, escapes, anchors, dot, `?`, `+`, `*`, `\d` and `\s`. A literal dollar sign in Blood source is written as `$$`. Invalid or excessive patterns fail closed. Maximums are 32 rules per stage, 128 bytes per pattern, 4 MiB per scanned field and 4,194,304 pattern-by-input byte pairs per scan.

These checks are a first line of defense. They do not inspect binary parts, decode escaped JSON, reconstruct fragmented data, scan request metadata or prevent all prompt injection. Validate metadata, tool definitions and destinations at the trust boundary.

## Route selection

Set `RouterConfig.conditions` to an ordered list of `ConditionRule` values. A nonempty user tag, metadata key and value, and minimum estimated message tokens must all match when specified. The first matching rule pins its zero-based target index within the eligible set. An ineligible index rejects the call. Use trusted metadata when routing across tenants.

`complete_hedged(config, request, hedge_after_ms)` runs two independent stateless single-target calls using nonblocking loopback reads. The second starts after the given delay. The first successful result closes both sockets. A provider can still perform work until its next cancellation point. Only loopback or mock targets, unary requests, no tools and no conditional routing are supported.

## Semantic cache

Open `SemanticCache.open(path)?` with a private SQLite path and close it using `defer SemanticCache.close(move cache)`. Supply an embedding as a slice of 1 to 4,096 finite float32 values, with nonzero norm. Use `SemanticCache.store(mut cache, scope, model, vector, answer, ttl_ms)?` only for reusable, public text. Do not cache personal data, tool results, private reasoning or sensitive facts. Embeddings themselves can reveal information. The trusted scope must separate tenants, system prompts, embedding versions, request options and policy versions.

`SemanticCache.lookup(mut cache, scope, model, vector, SEMANTIC_THRESHOLD)?` returns the best unexpired match at cosine similarity 0.95 or higher, tagged `SEMANTIC_HIT`. The search window is 2,000 rows per scope and model, and TTL is at most seven days. The caller supplies embeddings and applies output checks to hits. Skip semantic reuse for operations requiring exact answers.
