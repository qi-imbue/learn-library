With `serve` in terminal 1 and the `sleep 20` still in `git-commits`, start a sync in terminal 2. While `activity/commits` sleeps, ask from a third terminal:

```text
$ datalib-pipeline status .
request 01a26071-29cd-70de-ac47-b1436977f71c  by cli  roots activity/commits
running activity/commits  since 2026-12-10T14:52:38.735380+00:00  invocation 01a26071-29cf-777a-9711-ce3b618bbcd6
```

`status` reads `system/supervisor.sqlite` and prints one line per item, each starting with its kind: [[cite:cli]]

- `request`: an open request, with who opened it and its roots;
- `off`: a step turned off, and by whom;
- `running`: a step with a live process, and its invocation id;
- `owed`: what a step at rest still owed when its last run ended.

`status` reads the store the loop writes. It needs no connection to `serve`, and gives the same answer whichever process runs the loop.
