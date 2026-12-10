A following `sync` also tries the lock again whenever anything is announced, the lock's release included. [[cite:readme]] To see it, add `sleep 20` after `set -e` in `git-commits`, start `serve`, `sync` in terminal 2, and press Ctrl-C in terminal 1 while `activity/commits` sleeps. Terminal 2, abridged:

```text
datalib-pipeline: the loop on /Users/you/dl-demo/root is already running (held by pid 867); following request 01a26073-c1c1-… there
{"event":"run_plan","steps":[…]}
{"event":"invocation_start","step":"activity/weekly","verb":"prepare",…}
…
{"event":"invocation_start","step":"activity/commits","requests":["01a26073-c1c1-…"],…}
…
{"event":"request_end","request":"01a26073-c1c1-…","outcome":"done",…}
activity/commits                 succeeded, output unchanged
activity/weekly                  skipped_up_to_date
```

- On Ctrl-C, `serve` sent SIGINT to `activity/commits` and exited. The request stayed open. [[cite:cli]]
- `sync` took the lock, ran its own start-up work, and finished the request. Its stderr then became the event stream of chapter 1.
- `system/supervisor.sqlite`'s `invocations` table shows `activity/commits` twice: `stopped`, then `succeeded`.

Leave the `sleep 20` in place for now: the levels on `status` and `stop` need a step that is still running.
