Adding or changing `locks` does not make a step run again. With `activity/hours` given `locks = ["tracker-api"]`, and no new commit:

```text
$ datalib-pipeline sync . activity/commits 2>/dev/null
activity/commits                 succeeded, output unchanged
activity/churn                   skipped_up_to_date
activity/hours                   skipped_up_to_date
activity/authors                 skipped_up_to_date
activity/weekly                  skipped_up_to_date
```

- A step's fingerprint covers `id`, `command`, `inputs`, `params`, `env` and `code_version`. It leaves out `locks`. [[cite:protocol]]
- Locks change **when** a step may run, never what it writes. So a run made under other locks is still up to date. [[cite:readme]]
- The same holds for `--parallelism` and for a `[[locks]]` entry's `slots`.
