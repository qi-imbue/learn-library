`runner-lock` allows one loop per data root. Two loops would both write `system/supervisor.sqlite`, and both would start steps that write the same stores. [[cite:readme]]

Start a second `serve` in a third terminal, while the first still runs:

```text
$ datalib-pipeline serve .
{"event":"run_store_written"}
{"event":"run_store_written"}
```

It says no `holding`. It waits for the lock, and says why in the run store:

```text
$ sqlite3 system/runs/runs.sqlite \
    "select level, msg from log where msg like 'supervisor: another%'"
warn|supervisor: another process runs the loop on this root (held by pid 85838); taking over when it is done
```

Press Ctrl-C in terminal 1. The first `serve` exits with status 0, and the second prints `{"event":"holding"}`. The lock is a `flock(2)` lock, so the kernel releases it when its holder exits, however it exits. [[cite:readme]]
