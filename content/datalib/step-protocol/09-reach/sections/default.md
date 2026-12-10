Run the `curl` step from the table above (`curl -sS http://localhost:8765/`) twice: once with `network = "none"`, once with the line left out. The server's terminal shows one request, from the second run.

```text
$ datalib-pipeline sync . activity/try-net 2>/dev/null     # network = "none"
activity/try-net                 failed (data): … curl: (7) Failed to connect to localhost port 8765 …
$ datalib-pipeline sync . activity/try-net 2>/dev/null     # no network line
activity/try-net                 succeeded, changed its output
```

- **A step with no `network` line reaches whatever the machine reaches.** Its command starts as written, with no `sandbox-exec` and no seccomp filter. [[cite:configlib]] [[cite:configmodel]]
- The comment that `datalib-pipeline init` writes into `config.toml` says the opposite: `network = "any"   # left out, it reaches nothing`. The run above is what the runner does. [[cite:starter]]
- When the app opens a config, it writes `network = "any"` on every step that has no `network` line. Every step in a config the app has opened says what it reaches. [[cite:configmodel]]

Remove `activity/try-net` before going on.
