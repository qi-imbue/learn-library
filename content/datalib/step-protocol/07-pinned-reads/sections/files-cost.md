Add `env = { BACKLINKS_SLEEP = "5" }` to `notes/backlinks`. Edit a note and start a sync. Two seconds later, edit another note and start a second sync. The second `sync` hands its request to the first one's loop. [[cite:cli]]

While the step sleeps, the runner's `steps` table says why the download does not start:

```text
$ sqlite3 -header -column system/supervisor.sqlite "SELECT step, state, waiting_for,
    state_detail FROM steps WHERE step LIKE 'markdown/%' OR step LIKE 'notes/%'"
step             state    waiting_for  state_detail
---------------  -------  -----------  ---------------------------------------------------------
markdown/ingest  waiting  reader       waiting for notes/backlinks, which reads what this writes
notes/backlinks  running
```

The first sync's events, abridged to times and steps:

```json
{"ts":"15:10:02.999","event":"invocation_start","step":"notes/backlinks"}
{"ts":"15:10:08.098","event":"invocation_end","step":"notes/backlinks","status":"succeeded"}
{"ts":"15:10:08.101","event":"invocation_start","step":"markdown/ingest"}
```

The second download started 3 ms after the reader ended. A slow `files` reader holds up the next download for as long as it runs. [[cite:readme]]
