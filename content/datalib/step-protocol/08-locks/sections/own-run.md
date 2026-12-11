With the `tracker-api` lock declared and named on both tracker steps, commit and sync again:

```text
$ datalib-pipeline sync . 2>&1 >/dev/null | system/bin/timeline
15:49:51.1  start   tracker/pages
15:49:51.1  start   activity/commits
15:49:51.2  end     activity/commits
15:49:51.2  start   activity/hours
15:49:51.2  start   activity/authors
15:49:51.2  start   activity/weekly
15:49:51.2  end     activity/weekly
15:49:53.2  end     tracker/pages
15:49:53.2  start   tracker/tickets
15:49:53.2  end     activity/authors
15:49:53.2  end     activity/hours
15:49:55.2  end     tracker/tickets
```

`tracker/tickets` started only when `tracker/pages` ended. The rest of the pipeline ran beside them as before.

Nothing in the event stream says that a step is waiting for a lock. The gap between one step's `end` and the next one's `start` is the evidence.
