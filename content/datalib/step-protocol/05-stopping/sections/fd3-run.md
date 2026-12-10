To try it, kill the runner itself, here `sync`, with `kill -9` while the step runs. One second later:

```text
$ ps -ax | grep bin/diffstat          # nothing: the step has exited
$ wc -l < activity/diffstat/diffstat.tsv
    1943
$ datalib-pipeline status .
request 01a2607d-9bba-70fa-862b-1c529c7f4984  by cli  roots activity/diffstat
running activity/diffstat  since 2026-12-10T15:06:14.335854+00:00  invocation 01a2607d-9bbf-712d-8200-a33826bb7f99
```

- **The step stopped and committed** what it had, as on a stop. Its outcome line went nowhere: nobody reads its stdout any more.
- **`status` still lists the request and the invocation.** The killed runner could not close them. [[cite:readme]]
- **The next runner closes the invocation as stopped, and serves the request.** A later `sync . activity/commits` reported only its own steps, but kept running for 86 seconds more, until `activity/diffstat` had resumed from commit 1,943 and finished. [[cite:readme]]

Write the `os.kill` before any print in `watch_runner`: a print to the dead runner's stderr raises `BrokenPipeError`, and the thread would die before it signals.
