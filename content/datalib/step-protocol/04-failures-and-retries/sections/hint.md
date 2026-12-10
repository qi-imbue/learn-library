The step printed a **`hint`** before it failed: one sentence telling a person what to do. [[cite:protocol]]

```json
{
  "event": "hint",
  "step": "activity/builds",
  "msg": "Set $CI_TOKEN to a valid token for http://127.0.0.1:8321"
}
```

- **The app shows a hint apart from the log.** [[cite:protocol]]
- **`sync` does not print it in its report.** It is in the event stream on stderr, as the line above.
- **The run store keeps it as a `warn` log line** whose `fields` are `{"hint":true}`, in `system/runs/runs.sqlite`'s `log` table. [[cite:runssink]]

A hint suits a failure a person fixes: `auth` and `permission`. For a failure the runner retries, there is nothing for a person to do yet.
