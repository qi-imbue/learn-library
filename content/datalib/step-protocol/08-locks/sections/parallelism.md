`sync` takes `--parallelism N`. It sets both default locks, `network` and `cpu`, to N slots, over whatever the config says. [[cite:readme]] With the `cpu` entry above still at 2 slots:

```text
$ datalib-pipeline sync . activity/commits --parallelism 3 2>&1 >/dev/null | system/bin/timeline
15:50:10.3  start   activity/commits
15:50:10.4  end     activity/commits
15:50:10.4  start   activity/churn
15:50:12.4  end     activity/churn
15:50:12.4  start   activity/hours
15:50:12.4  start   activity/authors
15:50:12.4  start   activity/weekly
15:50:12.5  end     activity/weekly
15:50:14.5  end     activity/authors
15:50:14.5  end     activity/hours
```

Three `cpu` holders ran together, one more than the config's 2.

`--parallelism` changes no other lock. `tracker-api` keeps its 1 slot. [[cite:scheduler]]
