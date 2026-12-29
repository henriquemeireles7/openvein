# Durable agents

Choose a private, trusted directory outside the workspace for the database.
Each run needs a unique session ID and an absolute workspace path. The database, WAL and exported JSON hold
conversation text, settings and tool arguments. They are unencrypted. Never
pass credentials or private data through these messages, tools or settings.
The router's credentials are supplied again by the host when it resumes.

```sh
openvein agent --workspace "$PWD" --mode readwrite --prompt "write result.txt" \
  --checkpoint-db "$HOME/runs.db" --run-id sample --require-approval write
openvein agent --workspace "$PWD" --mode readwrite --checkpoint-db "$HOME/runs.db" \
  --resume sample --approve demo-c1
```

These examples use the offline demo. Inspect every pending call before
approving. Use `--deny ID` to reject one. Include one decision per pending
call. Resuming without decisions returns the same pause. Supply the original
provider, model, workspace and tool mode. A completed run can be read again
without executing tools. Subprocess execution, streamed delivery and mixing
chat logs or trace output with durable checkpoints are unsupported.

Use `run_durable_agent` with `PiAgentConfig.checkpoint_db_path` or open a
`CheckpointStore` and call `resume_durable_agent`, `load_run_state` or
`export_run_json`. The latter returns the latest snapshot and ordered event
metadata. Driver and credentials remain outside the snapshot.

The agent reserves the session, step and call ID before invoking a tool.
Its result and the advanced cursor commit atomically. Reopening after that
commit skips the completed call. A crash between reservation and commit
leaves an uncertain outcome. A retry stops without invoking the tool again.
Reconcile the effect in the host before taking further action. A model
request interrupted before its response is saved can be repeated.
