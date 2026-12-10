**`queued`** is the number the app reads for progress: how much work is ahead of the step now. [[cite:protocol]]

- While the step runs, the Manage screen's Status column shows `queued`, and an **ETA** (estimated time to completion) drawn from the pace at which `done_total` rises. [[cite:protocol]]
- The app needs at least 15 seconds of measurements before it shows an ETA. A step whose numbers have not moved for 60 seconds shows "stalled". [[cite:queue]]
- When the step ends, the runner sets `queued` to zero. If the step failed or stopped, what `queued` held is kept as **`owed`**. [[cite:protocol]]

Add a path that does not exist after `infra` and sync. The step fails at the fifth of six paths:

```text
$ datalib-pipeline status .
owed activity/commits  2  as of invocation 01a26071-b30d-…
```

A step that succeeds owes nothing. A step that gives up with work left must therefore exit non-zero. [[cite:protocol]]
