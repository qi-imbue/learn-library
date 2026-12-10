Stop the first version of `diffstat` 12 seconds into a run (the next levels show how to send a stop):

```text
activity/diffstat                stopped
$ wc -l < activity/diffstat/diffstat.tsv
     500
```

What happened:

- **Python's default answer to SIGINT is to raise `KeyboardInterrupt`.** The program printed a traceback and died of the signal. The runner recorded `"signal":2`.
- **The runner recorded the step as `stopped`, not failed**, because it had asked it to stop. [[cite:subprocess]]
- **Only the last batch survived.** The file held the 500 commits of the first batch commit. The rows done since were lost.
- **The runner recorded no version.** The step printed no outcome line, so nothing that reads `activity/diffstat` would see even those 500 rows as new. [[cite:protocol]]
