`datalib-pipeline compact .` gives disk space back. It runs each step whose program declares the verbs once, with one of two flags appended: [[cite:protocol]]

- `--collect`, by default, is lossless: it deletes only data no commit refers to.
- `--compact`, with `--drop-old-versions-on-derived-data`, may also drop history nothing reads.

The step reports its version as a run would. It kept its content, so nothing downstream runs again. It may also report its size:

```json
{"event":"outcome","store_bytes":{"before":6600,"after":3100},"outputs":[]}
```

While it runs, the loop holds that step and every step that reads it. After an upgrade has run steps again, the loop also compacts each of them whose program takes `--compact`, without being asked. [[cite:protocol]]
