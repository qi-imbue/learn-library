`all` counting only on success leaves a gap. Suppose `web` is deleted, and a sync records its problem. Then:

1. `web` is cloned again at the same path, and is now fine.
2. A new path is added at the end of the list: `new-svc`, a repository with no commits yet. `git log` fails on it.

```text
$ datalib-pipeline sync . 2>/dev/null
activity/commits    failed (data): step activity/commits exited with exit status: 128:
                    fatal: your current branch 'main' does not have any commits yet
activity/weekly     skipped_up_to_date
$ sqlite3 activity/commits/problems.sqlite "SELECT scope_key FROM problems"
repo:/Users/you/src/web
```

The run read `web` successfully. Its row stays, because the run failed and never printed the `covered` line, which would not have counted anyway. The person sees a problem for a repository that is fine.
