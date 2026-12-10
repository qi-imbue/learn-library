A `sync` that finds the lock held is never refused. It writes its request and **follows** it: it waits until the request's row closes, then prints the request's report. [[cite:readme]] [[cite:cli]]

What it prints while following:

| stream | what is on it |
|---|---|
| stderr | two plain lines: which process holds the loop, and the request's outcome |
| stdout | the report, one line per step, read from `request_steps` |
| exit status | `0` done, `2` failed, `130` stopped [[cite:cli]] |

The step events (`invocation_start`, `invocation_end`, the steps' log lines) are not on its stderr. They are in the run store, `system/runs/runs.sqlite`, which `serve` writes. [[cite:protocol]]
