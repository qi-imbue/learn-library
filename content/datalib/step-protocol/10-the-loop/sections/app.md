The desktop app's server, `datalib-http`, keeps a `datalib-pipeline serve` running as its child process for as long as it is up. [[cite:readme]] Started on the same root:

```text
$ DATALIB_BIND=127.0.0.1:0 datalib-http . --no-open
$ pgrep -P 97596 | xargs ps -o pid,ppid,command -p   # 97596: datalib-http
  PID  PPID COMMAND
97603 97596 …/datalib-pipeline serve /Users/you/dl-demo/root --binary-dir …
$ cat system/runner-lock
held by pid 97603
```

- Every Sync button in the app writes a request row, which that child serves. A `sync` in a terminal follows its request there, as it followed the `serve` in terminal 1. [[cite:readme]]
- The server takes a lock of its own, `system/lock`. A server that starts while another process holds `runner-lock` starts its child anyway; the child waits for the lock. [[cite:readme]]
- If the child dies, the server starts it again after one second, doubling the wait up to a minute. [[cite:readme]]
- The contents of `runner-lock` only name the last holder. They are never used to decide whether the lock is held. [[cite:readme]]
