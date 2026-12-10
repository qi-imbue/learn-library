With the flag, the loop check and the `cancelled` outcome, stop the step 10 seconds into its next run. (This version also has a check on `git show`'s exit status, which a later level explains.)

```text
activity/diffstat                stopped
$ wc -l < activity/diffstat/diffstat.tsv
    1024
```

The step's own log said:

```text
500 commits already done, 7063 to do
stopped after 1024 commits
```

- **It resumed** from the 500 commits the first version had committed.
- **It kept every commit it finished**: 1,024, not a multiple of 500.
- **It ended 14 ms after the stop** was asked for, with exit status 130.
- **The runner recorded its version**, `d58784584027fb0a`, in `system/supervisor.sqlite`'s `sinks` table.
