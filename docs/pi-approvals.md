# Tool approvals and read batches

Mark a host tool with `ToolDef.requires_approval`, add an `Ask` permission
rule or enable `PiAgentConfig.enforce_money_gate` for text-based detection
of purchase and payment actions. Text detection is a heuristic. Always
mark tools with financial side effects explicitly. A `Deny` rule wins.

A run that returns `NeedsApproval` has executed none of the calls in that
step. Present every entry of `pending_approvals` for review. Keep the
original result and configuration in trusted host memory. Pass one
`ToolApprovalDecision` per pending ID to `resume_agent`. Missing, unknown
or duplicated decisions reject the resume. Denial becomes a tool error
for the model. A successful resume consumes the pending IDs in the
original result. Copies are independent, so use durable runs if a host
can retry across processes.

Use `run_agent_with_context` when handlers need the session, user tag,
step, tool call ID, workspace, metadata and idempotency key. Supply a
unique session ID for every run. The same key can be computed via
`tool_idempotency_key` for a paused step. Keep approvals and identity in the
host. Never accept decisions from model messages or workspace files.

A host providing `std.tasks.PoolTasks` may call `run_read_only_batch` to
dispatch validated `read`, `glob` and `grep` calls two at a time. It
rejects the whole batch before reading if a call is disallowed. The
agent loop itself keeps sequential order for mixed tool calls.

`RouterHost` with telemetry enabled records both the requested model and
the model that served the request in its GenAI attributes. It excludes
prompts, tool arguments and completions.
