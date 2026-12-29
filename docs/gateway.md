# Local gateway and experiments

Run `openvein serve --provider mock --port 14100` and send this request twice.
The default cache stays in memory. Look for `X-Openvein-Cache` changing from
`MISS` to `HIT`. Set `X-Openvein-Cache-Ttl: 0` to bypass reuse.

```sh
curl -i http://127.0.0.1:14100/v1/chat/completions \
  -H 'Content-Type: application/json' \
  -d '{"model":"mock","messages":[{"role":"user","content":"Hello"}]}'
```

The gateway also accepts unary Anthropic messages at `/v1/messages` and
single-string embeddings at `/v1/embeddings`. OpenAI streaming returns SSE
frames after completion because the poll server buffers responses. Inspect
`/health`, `/metrics` and `/v1/models` with GET. Use a private directory for
`--cache-db` because stored responses may contain user data. Keep the listener
on loopback. For shared access use a trusted TLS proxy and require bearer auth.

## Virtual keys

Use a separate ledger file. The create command prints a new credential once.
Keep it out of shell history, transcripts and logs. A zero budget permits
free models only. Daily and monthly limits cover rolling 24-hour and 30-day
periods. RPM and TPM count requests and tokens over the previous minute.

```sh
openvein keys create --db usage.db --label local --models mock --rpm 2
openvein keys list --db usage.db
openvein serve --keys-db usage.db --provider mock
openvein usage --db usage.db
openvein keys revoke --db usage.db --id "$KEY_ID"
```

Supply the issued bearer key on each request. Key mode rejects embeddings
because the gateway cannot reserve their cost. Each accepted chat reserves
capacity before dispatch. A process crash can leave a reservation outstanding.
Reconcile it against provider records before granting replacement capacity.

## Sticky functions

Use the [offline configuration](../examples/openvein.toml) to split sessions
between two mock variants. This mode uses a separate database and supports
the single bearer token in `OPENVEIN_SERVE_TOKEN`. It cannot be combined
with `--keys-db`. Cloud targets require a vault label. Keep credentials
out of TOML.

```sh
openvein config validate examples/openvein.toml
openvein serve --config examples/openvein.toml --experiments-db experiments.db
```

In a second terminal send a request. The function chooses the model. Reuse
the session header to keep the same variant. Functions accept single-response
requests without tools or streaming. Each call gets a distinct
inference ID, including cached replies.

```sh
curl http://127.0.0.1:14100/v1/functions/answer \
  -H 'X-Openvein-Session: demo-1' -H 'Content-Type: application/json' \
  -d '{"messages":[{"role":"user","content":"Hello"}]}'
```

Submit one score between 0 and 1 to `POST /v1/feedback` as JSON with fields
`inference_id` and `score`. Read the breakdown with
`openvein experiments report --function answer --db experiments.db --json`.
A variant with zero ratings has no observed mean score. Cost is in millionths
of a US dollar. The latency column is the nearest-rank 95th percentile in ms.
