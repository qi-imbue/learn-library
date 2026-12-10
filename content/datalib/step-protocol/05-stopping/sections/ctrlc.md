Ctrl-C in the terminal running `sync` does the same as `stop`, for that `sync`'s own request: [[cite:cli]]

```text
$ datalib-pipeline sync . activity/diffstat 2>/dev/null
^Cactivity/diffstat                stopped
$ echo $?
130
```

The terminal's SIGINT reaches `sync`, but not the step: the step is in a process group of its own. `sync` then sends the step its SIGINT, as for a stop. [[cite:protocol]]

**A second Ctrl-C exits at once.** `sync` then sends SIGKILL to every step's process group, without waiting out the 15 seconds, and exits 130. [[cite:pipelinebin]] Tried on the step that ignores SIGINT, the step was gone right after; but `status` still listed it:

```text
running activity/stubborn  since 2026-12-10T14:57:53.866365+00:00  invocation 01a26075-f8ca-72c2-b701-a07ffa827f78
```

The next `datalib-pipeline` to run the loop closes that record as stopped. [[cite:readme]]
