Sync twice, then commit to the repository and sync again:

```text
$ datalib-pipeline sync . 2>/dev/null
activity/commits                 succeeded, output unchanged
activity/weekly                  skipped_up_to_date
$ git commit --allow-empty -m "change 4"     # in the repository
$ datalib-pipeline sync . 2>/dev/null
activity/commits                 succeeded, changed its output
activity/weekly                  succeeded, changed its output
```

- `activity/commits` has no inputs, so it runs on every sync. [[cite:cli]]
- Its version is `HEAD`. With no new commit, the version stays the same, and `activity/weekly` is skipped.
- A new commit moves `HEAD`, so `activity/weekly` runs.
