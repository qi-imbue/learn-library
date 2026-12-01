A long step can seal part of its output while it still runs, with a **checkpoint** line: [[cite:protocol]]

```json
{"event":"checkpoint","step":"me","version":"a1b2","rows":340}
```

- A checkpoint records the version, so a killed run keeps what it sealed.
- If the producer also printed `{"event":"capabilities","step":"me","streams_output":true}`, a pinned reader may start on each seal while the producer goes on.
- A step with `start = "after_inputs_settle"` waits instead, and runs once everything upstream has stopped.
- A reader that spends long on one seal says how much of it has read, as a `read` metric labelled `from` with the producer's id. Its queue then falls, and has an ETA, while it runs.

Every download and every `render_markdown` step that `datalib-step` ships works this way. [[cite:protocol]]
