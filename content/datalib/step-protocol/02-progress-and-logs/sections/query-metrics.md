The metrics of `activity/commits`'s newest invocation:

```sh
sqlite3 -header -column ~/dl-demo/root/system/runs/runs.sqlite "
  SELECT name, value FROM invocation_metrics
   WHERE invocation_id = (SELECT invocation_id FROM invocations
                           WHERE step = 'activity/commits'
                           ORDER BY started_at_utc DESC LIMIT 1)"
```

```text
name                value
------------------  -------
commits_read_total  21
done_total          5
failed_passes       0
items               21
owed                0
queued              0
rss_bytes           0
rss_peak_bytes      1704344
```

- `commits_read_total` and `items` came from the step. `done_total` and `queued` came from its progress events.
- The runner adds the rest. `rss_bytes` and `rss_peak_bytes` are the memory of the step's processes, sampled every two seconds. [[cite:protocol]]
