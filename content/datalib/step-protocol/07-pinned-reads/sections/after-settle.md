Six short runs suit a step that is cheap per run. A step whose every run costs about the same, however little moved, can wait for the producers to finish instead. Add to `notes/backlinks`: [[cite:protocol]]

```toml
start = "after_inputs_settle"
```

Append a line to every note, and sync `notes/import` again:

```json
{"ts":"15:11:59.611","event":"checkpoint","step":"notes/import","version":"7f20b116…","rows":500}
…
{"ts":"15:12:05.072","event":"checkpoint","step":"notes/import","version":"b71eeb71…","rows":499}
{"ts":"15:12:06.118","event":"invocation_end","step":"notes/import","status":"succeeded"}
{"ts":"15:12:06.121","event":"invocation_start","step":"notes/backlinks"}
{"ts":"15:12:06.192","event":"log","step":"notes/backlinks","msg":"read 2999 notes at b71eeb71"}
```

- The step starts once nothing upstream of it is running or about to run, and runs once, on what the producers ended with. [[cite:protocol]]
- It holds no lock. If a sync that starts meanwhile moves what it read, it runs again once its producers are done. [[cite:protocol]]
- The default is `start = "on_each_seal"`. Like `reads`, `start` is not in the fingerprint. [[cite:protocol]]
