`datalib-pipeline reset <root> <step>` empties what a step wrote, so that its next run starts from nothing. [[cite:cli]] For a program that does not declare `--reset`, the runner deletes the step's tree itself. [[cite:protocol]]

```text
$ datalib-pipeline reset . activity/weekly
$ ls activity/weekly
weekly.tsv
```

`weekly.tsv` is back already. The stderr stream, abridged, shows why:

```json
{"event":"invocation_start","step":"activity/weekly", …}
{"event":"invocation_end","step":"activity/weekly","status":"succeeded", …}
{"event":"request_end","outcome":"done","steps":[{"step":"activity/weekly","changed":true, …}]}
```

1. The runner deleted `activity/weekly/`.
2. It replaced the step's record with one that has never succeeded. [[cite:protocol]]
3. It opened a sync request for the step. A step that reads an input is run again at once. [[cite:protocol]]
