The lines of `activity/weekly`'s newest invocation, with the process that wrote each:

```sh
sqlite3 -header -column ~/dl-demo/root/system/runs/runs.sqlite "
  SELECT l.seq, p.process, l.level, l.stream, l.msg
    FROM log l JOIN processes p USING (process_id)
   WHERE l.invocation_id = (SELECT invocation_id FROM invocations
                             WHERE step = 'activity/weekly'
                             ORDER BY started_at_utc DESC LIMIT 1)
   ORDER BY l.seq"
```

```text
seq  process  level  stream  msg
---  -------  -----  ------  ------------------------------------------------
142  dag      info           started for 01a26074-d827-71dc-88dc-16f579175297
143  step     info   stderr  counted commits
```

- The first line is the runner's own, naming the sync request it started the step for.
- `seq` orders the lines across the whole store. [[cite:logging]]
