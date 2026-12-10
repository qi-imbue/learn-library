`sync` writes a stream of JSON events to stderr, one per line, which `2>/dev/null` hid. [[cite:cli]] Abridged:

```json
{"event":"run_plan","steps":[{"step":"activity/commits","group":"activity"}]}
{"event":"invocation_start","step":"activity/commits","fingerprint":"85caaadd…"}
{"event":"invocation_end","step":"activity/commits","status":"succeeded","exit_code":0,"attempts":1}
{"event":"request_end","outcome":"done","steps":[{"step":"activity/commits","changed":false}]}
```

- An **invocation** is one process the runner started for a step.
- A **request** is one sync someone asked for. The runner records each in `system/supervisor.sqlite`. [[cite:readme]]
- The same lines, with every log line a step prints, are kept in `system/runs/runs.sqlite`. [[cite:protocol]]
