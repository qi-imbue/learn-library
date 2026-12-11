Commit to the repository, then sync with the config as it stands, where no step names a lock:

```text
$ datalib-pipeline sync . 2>&1 >/dev/null | system/bin/timeline
15:49:48.9  start   tracker/pages
15:49:48.9  start   tracker/tickets
15:49:48.9  start   activity/commits
15:49:48.9  end     activity/commits
15:49:48.9  start   activity/hours
15:49:48.9  start   activity/authors
15:49:48.9  start   activity/weekly
15:49:49.0  end     activity/weekly
15:49:51.0  end     activity/hours
15:49:51.0  end     activity/authors
15:49:51.1  end     tracker/pages
15:49:51.1  end     tracker/tickets
```

- The three `network` holders started together. Three is under its 4 slots.
- The three `cpu` holders started together once `activity/commits` ended. They wait for it only because it is their input.
- Both tracker steps held a request open at the same time. Against the real tracker, one of them would have been refused.
