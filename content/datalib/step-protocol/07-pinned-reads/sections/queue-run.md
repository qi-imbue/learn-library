Append another line to every note and sync `notes/import`, still with `after_inputs_settle`. The metric events for `notes/backlinks`, abridged:

```json
{"ts":"15:12:15.015","name":"queued","labels":{"from":"notes/import"},"value":500}
{"ts":"15:12:16.111","name":"queued","labels":{"from":"notes/import"},"value":1000}
…
{"ts":"15:12:20.394","name":"queued","labels":{"from":"notes/import"},"value":2999}
{"ts":"15:12:21.470","name":"read","labels":{"from":"notes/import"},"value":1000}
{"ts":"15:12:21.470","name":"queued","labels":{"from":"notes/import"},"value":1999}
{"ts":"15:12:21.473","name":"read","labels":{"from":"notes/import"},"value":2000}
{"ts":"15:12:21.473","name":"queued","labels":{"from":"notes/import"},"value":999}
{"ts":"15:12:21.476","name":"read","labels":{"from":"notes/import"},"value":2999}
{"ts":"15:12:21.476","name":"queued","labels":{"from":"notes/import"},"value":0}
```

- The queue grew by 500 at each seal, while the step waited.
- Each `read` took that many off it. The runner counts what came off, so the Manage screen's ETA has a pace while the step runs. [[cite:protocol]]
- The Markdown download sends no checkpoints, so a consumer of it has no `queued{from=markdown/ingest}` to report against.
