Turning the step on by hand does not last:

```text
$ datalib-pipeline turn-on . activity/weekly
turned on activity/weekly, which the runner, because the step refused --prepare: … had turned off
$ datalib-pipeline sync . 2>/dev/null
activity/commits                 succeeded, output unchanged
$ datalib-pipeline status .
off activity/weekly  by the runner, because the step refused --prepare: …
```

The sync's loop ran `--prepare`, which refused again. The runner turns the step back on at a later start whose `--prepare` does not refuse. [[cite:protocol]] Two changes get there:

1. **Install the newer program.** Its `--prepare` accepts shape 3. The next sync turns `activity/weekly` on, and runs it.
2. **Reset the step.** `datalib-pipeline reset . activity/weekly` deletes `weekly.sqlite` before its loop's `--prepare` runs. That `--prepare` finds nothing, so the step is on again, and the reset's request rebuilds it in shape 2.
