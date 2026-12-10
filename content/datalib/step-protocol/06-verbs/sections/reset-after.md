Reset `activity/commits` again:

```text
$ datalib-pipeline reset . activity/commits
$ wc -c activity/commits/commits.tsv
       0 activity/commits/commits.tsv
$ cat activity/weekly/weekly.tsv
```

- The stream shows an `invocation_start` for `activity/commits` with `"verb":"reset"`.
- `activity/weekly` then ran on the empty input and succeeded. Its `weekly.tsv` is empty.

The next sync fills both again:

```text
$ datalib-pipeline sync . 2>/dev/null
activity/commits                 succeeded, changed its output
activity/weekly                  succeeded, changed its output
$ cat activity/weekly/weekly.tsv
2026-W44	1
2026-W45	2
2026-W50	1
```
