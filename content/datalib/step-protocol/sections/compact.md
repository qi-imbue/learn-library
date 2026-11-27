`datalib-pipeline free-disk-space` gives disk space back. It runs each step whose program declares the verbs with one of two flags: [[cite:protocol]]

- `--collect` is lossless: it deletes only data no commit refers to.
- `--compact` may also drop history nothing reads.

The step reports its version as a run would. It kept its content, so nothing downstream runs again. It may also report its size:

```json
{"event":"outcome","store_bytes":{"before":6600,"after":3100},"outputs":[]}
```

While it runs, the loop holds that step and every step that reads it. [[cite:protocol]]
