# Agent session logs

Keep the session path in a private, trusted directory outside the agent workspace.
Each file has one writer. Prompts and final replies are stored locally after
secret redaction. Avoid private data in prompts. The file is unencrypted.

```sh
openvein agent --workspace . --session "$HOME/example.jsonl" --prompt "hello"
openvein agent --workspace . --session "$HOME/example.jsonl" --prompt "next"
openvein agent --workspace . --session "$HOME/example.jsonl" --fork 2 --prompt "alternate"
openvein session tree "$HOME/example.jsonl"
openvein agent --workspace . --session "$HOME/example.jsonl" --resume 4 --prompt "continue"
```

Each completed turn adds two numbered records. A fork inserts a labeled
branch point before the new turn. Resume uses that node's ancestors without
inserting a label. With neither flag the newest record is the parent.
Tool transcripts are excluded from this chat history. A malformed record,
nonpreceding parent, incomplete final line or changed length blocks append.
Logs are bounded at 16 MiB and 50,000 records.

For host apps, set `PiAgentConfig.steering.path` to an existing, trusted UTF-8
inbox of at most 64 KiB. Append one correction per line. Complete lines are
read after tool replies before the next request. Set the initial cursor
to the number of already consumed lines when reusing an inbox.

Call `discover_skills(root)` and `available_skills` for the index, then
`load_skill_body` for a selected entry. A skill lives in `name/SKILL.md`.
The front matter subset supports name, simple quoted or plain descriptions,
and indented description continuations. Headers must fit in 4 KiB and files
in 64 KiB. Treat skill contents as untrusted project data.
