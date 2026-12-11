Change a file in the repository, commit, and sync only the commit activity:

```text
$ datalib-pipeline sync . activity/commits 2>&1 >/dev/null | system/bin/timeline
15:50:01.9  start   activity/commits
15:50:01.9  end     activity/commits
15:50:01.9  start   activity/churn
15:50:04.0  end     activity/churn
15:50:04.0  start   activity/hours
15:50:04.0  start   activity/authors
15:50:04.0  start   activity/weekly
15:50:04.1  end     activity/weekly
15:50:06.1  end     activity/authors
15:50:06.1  end     activity/hours
```

- All four `cpu` holders were due at once, when `activity/commits` ended.
- The runner started `activity/churn` first, holding every `cpu` slot. The three others waited until it ended, then ran together.
- Had one of the three started first, `activity/churn` would have waited for all three to end. [[cite:tick]]
