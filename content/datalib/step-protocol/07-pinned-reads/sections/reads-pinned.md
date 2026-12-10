Add one line to `notes/backlinks`:

```toml
reads = "pinned"
```

Repeat the two syncs. Now the second download runs while the step sleeps:

```json
{"ts":"15:10:18.587","event":"invocation_start","step":"notes/backlinks"}
{"ts":"15:10:20.502","event":"invocation_start","step":"markdown/ingest"}
{"ts":"15:10:20.610","event":"invocation_end","step":"markdown/ingest","status":"succeeded"}
{"ts":"15:10:23.684","event":"invocation_end","step":"notes/backlinks","status":"succeeded"}
{"ts":"15:10:23.687","event":"invocation_start","step":"notes/backlinks"}
```

- A `pinned` step holds no lock on what it reads, so the writer may go on writing. [[cite:readme]]
- In exchange the step promises to read only the version that `DATALIB_READS` names. [[cite:protocol]]
- The download moved the store during the step's run, so the runner ran the step again as soon as it ended. [[cite:protocol]]
- `reads` is not in the fingerprint. Changing it changes when the step may run, and does not by itself make it run. [[cite:protocol]]
