Sync:

```text
$ datalib-pipeline sync . 2>/dev/null
activity/commits    failed (data): step activity/commits exited with exit status: 128:
                    fatal: cannot change to '/Users/you/src/infar': No such file or directory
activity/weekly     skipped_up_to_date
```

- `git` exits with status 128 at `infar`. `set -e` ends the script there.
- The `mv` at the end never runs, so `commits.tsv` keeps the previous sync's contents. New commits in the other four repositories are missing from it.
- `activity/weekly` is skipped, because its input reported no new version.
- The sync as a whole exits with status 2. [[cite:cli]]

One mistyped path stops the whole pipeline until a person edits the config.
