# Connection reuse, rate limits and tool servers

## Loopback HTTP

A long-lived worker can own one `openvein.router.ConnPool.new()` and release it with `defer openvein.router.ConnPool.close(move pool)`. Use a separate pool for each tenant. Build a local provider plan with `build_provider_plan(target, request, "")`, then send it with `ConnPool.post(mut pool, plan.url, plan.headers.view_of(), plan.body_json, timeout_ms, cap)`. Use `ConnPool.post_stream` with an additional byte callback for incremental reads. These low-level functions return HTTP results and do not apply router middleware, billing or fallback. Do not retry a failed POST blindly.

Only HTTP loopback is eligible. A worker retains at most one socket, keyed by authority. A switch of authority, five idle seconds, a close directive, callback cancellation, incomplete response, ambiguous framing or a failed exchange discards the socket. Reuse requires HTTP/1.1 and a single body length. Ordinary router calls keep their existing socket lifecycle.

Remote providers still use curl with credentials in stdin. The pinned HTTP library supports TLS via `tls.io` with random and system certificate services. Its HTTPS operation is a single exchange, and replacing curl would require new host services and a separate streaming transport. There is no remote connection pool here.

## Rate limits

Set `RouteTarget.api_key_pool` to up to 32 unique `openvein.core.KeyLabel` entries. Use vault labels with weights from 1 to 100. Leave `api_key_inline` empty. The router prefers higher weights, fewer uses and fewer recent failures. A 429 cools down that key and tries another eligible label, even with no ordinary retries left. It leaves the provider breaker alone. A fully cooling pool returns the earliest remaining delay in `RouterError.retry_after_ms`.

The parser accepts delta seconds and GMT HTTP dates, capped at a day. Missing or invalid values map to zero. A pooled key with no usable delay gets a one-second cooldown. For ordinary retries the router stops if the suggested delay exceeds its configured maximum. HTTPS unary header extraction requires curl 7.84 or newer.

## Stdio tool bridge

Only start executables that you trust. They run with the host's operating system permissions. The bridge validates the full program path and fixed arguments with the host's `bloodkit.proc.ProcPolicy`. It clears the child environment. The allowlist does not sandbox filesystem access. Never accept a command supplied by a model.

```sh
openvein mcp --name local --allow /absolute/path/to/trusted-server
openvein mcp --name local --allow /absolute/path/to/trusted-server --tool mcp.local.echo --args '{"text":"demo"}'
```

`--allow` authorizes that path for one CLI invocation. Repeat `--arg` for fixed startup arguments. Use synthetic data on the command line because shells can retain history. For library use configure `McpServerConfig`, inspect `mcp_discover`, and call `mcp_invoke` only after host permission checks. Each invocation opens a fresh session, initializes it, lists up to 64 tools, checks the requested name and invokes it. Results are framed as tool output with secret redaction. Default timeout is ten seconds. `--timeout-ms` accepts 1 through 60,000. The bridge supports one response per line, one page of tools, JSON object arguments up to 3,500 bytes and text results. Servers requiring interactive callbacks, extra notifications or persistent sessions are outside this subset.
