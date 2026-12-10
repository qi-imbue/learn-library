For the refused attempt in `activity/try-net` (a held step whose program tried to connect to `127.0.0.1:8765`), the runner writes an `error` line in the step's log, from `datalib_dag::network_attempts`. Its message:

> the sandbox refused Python (pid 4760) network-outbound remote:*:8765: this step may not reach the network

It also writes an error row into `sandbox.sqlite`, in the step's own folder. That file is plain SQLite:

```text
$ sqlite3 -line activity/try-net/sandbox.sqlite \
    'select stage, severity, reason, scope_key, field, sample from problems'
    stage: run
 severity: error
   reason: network_refused
scope_key: process:Python
    field: network-outbound remote:*:8765
   sample: network-outbound remote:*:8765 (pid 4760)
```

- The file is read with the step's own problems, so the row shows in the app's problems grid. [[cite:configmodel]]
- The runner never clears the row. A person mutes it once they have seen it. [[cite:configmodel]]
