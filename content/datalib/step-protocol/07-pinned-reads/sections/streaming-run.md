`datalib-pipeline sync . notes/import`, its events abridged:

```json
{"ts":"15:11:43.899","event":"invocation_start","step":"notes/import"}
{"ts":"15:11:44.187","event":"capabilities","step":"notes/import","streams_output":true}
{"ts":"15:11:44.268","event":"checkpoint","step":"notes/import","version":"cd246c01…","rows":500}
{"ts":"15:11:44.269","event":"invocation_start","step":"notes/backlinks"}
{"ts":"15:11:44.294","event":"log","step":"notes/backlinks","msg":"read 500 notes at cd246c01"}
{"ts":"15:11:44.298","event":"invocation_end","step":"notes/backlinks","status":"succeeded"}
{"ts":"15:11:45.371","event":"checkpoint","step":"notes/import","version":"0b642a56…","rows":500}
{"ts":"15:11:45.372","event":"invocation_start","step":"notes/backlinks"}
{"ts":"15:11:45.398","event":"log","step":"notes/backlinks","msg":"read 500 notes at 0b642a56"}
…
{"ts":"15:11:49.795","event":"log","step":"notes/backlinks","msg":"read 499 notes at 2e2a3930"}
{"ts":"15:11:50.817","event":"invocation_end","step":"notes/import","status":"succeeded"}
```

- `notes/backlinks` started 1 ms after the first seal, while `notes/import` went on.
- It ran once per seal, six times, each a new process and never two at once. Each read only the 500 notes its seal added. [[cite:protocol]]
- It did not run a seventh time. The producer ended on the commit it last sealed, which the step had already read. [[cite:protocol]]
