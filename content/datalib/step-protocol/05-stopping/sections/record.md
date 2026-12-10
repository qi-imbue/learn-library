In the stderr event stream of the stopped `sync`, abridged, the request closed first, and the step's invocation ended 4 ms later:

```json
{
  "event": "request_end",
  "outcome": "stopped",
  "steps": [{"step": "activity/diffstat", "attempts": 0, "changed": false}]
}
{
  "event": "invocation_end",
  "status": "stopped",
  "exit_code": 130,
  "attempts": 1
}
```

- **A stop closes the request at once**, without waiting for the step. [[cite:readme]] So the request's row says `attempts: 0` and `changed: false`, although the step ran one attempt and committed a new version.
- **A step the runner stopped has neither failed nor run.** The next sync that wants it runs it again. [[cite:readme]]
- **A step that ends `cancelled` without being asked has failed.** Report `cancelled` only after a stop. [[cite:readme]]
