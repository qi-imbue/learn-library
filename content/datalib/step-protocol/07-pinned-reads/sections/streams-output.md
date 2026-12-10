A checkpoint alone does not let a consumer start early. The producer must also print this once, before its first checkpoint: [[cite:protocol]]

```json
{"event":"capabilities","step":"me","streams_output":true}
```

- It promises that a reader of the output sees each seal whole, never half a write. A reader pinned to a doltlite commit does. [[cite:readme]]
- The program declares it, not the config, since only its author knows what it does to its output between seals. [[cite:readme]]
- Without it, every consumer waits for the producer to finish. A `files` consumer waits either way. [[cite:protocol]]

The Markdown download prints the opposite on every run. Its `version` there is the commit `datalib-step` was built from. [[cite:protocol]]

```json
{"event":"capabilities","step":"markdown/ingest","streams_output":false,"version":"94cec97c…"}
```

So `notes/backlinks` waits for the whole download, whatever its `reads`. Datalib's downloads that do stream are web sources, such as Slack and mail. [[cite:protocol]]
