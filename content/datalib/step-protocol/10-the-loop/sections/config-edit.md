Edit `config.toml` while `serve` runs. Add `"Ann"`, an author in the test repository, to `activity/weekly`'s `params.exclude_authors`. This changes the step's fingerprint, so chapter 1 says the step is due. Then sync:

```text
$ datalib-pipeline sync . 2>/dev/null
activity/commits                 succeeded, output unchanged
activity/weekly                  skipped_up_to_date
$ datalib-pipeline sync . 2>/dev/null
activity/commits                 succeeded, output unchanged
activity/weekly                  skipped_up_to_date
```

`weekly.tsv` still counts Ann's commits. The running `serve` read `config.toml` once, when it started, and still uses that config. [[cite:round]]

A plain `sync` with no `serve` running reads the config each time it starts, so chapter 1 never met this.
