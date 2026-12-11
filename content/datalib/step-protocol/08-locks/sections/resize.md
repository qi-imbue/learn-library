A `[[locks]]` entry named like a default lock resizes it: [[cite:readme]]

```toml
[[locks]]
name = "cpu"
slots = 2
```

```text
$ datalib-pipeline sync . activity/commits 2>&1 >/dev/null | system/bin/timeline
15:50:06.1  start   activity/commits
15:50:06.1  end     activity/commits
15:50:06.1  start   activity/churn
15:50:08.2  end     activity/churn
15:50:08.2  start   activity/hours
15:50:08.2  start   activity/authors
15:50:10.3  end     activity/hours
15:50:10.3  start   activity/weekly
15:50:10.3  end     activity/authors
15:50:10.3  end     activity/weekly
```

Two `cpu` slots: `activity/weekly` started only when `activity/hours` freed one.
