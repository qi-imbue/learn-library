The `probe-git` program (the "Check connection" answer for a `git_activity` source), run by hand from the data root:

```text
$ p=system/packages/56eab4154f898321/bin/probe-git
$ DATALIB_DAG_PARAMS='{"repo": "/Users/you/src/project"}' $p | jq .
{
  "mode": "local",
  "account": {
    "id": "/Users/you/src/project",
    "message_estimate": 6
  },
  "items": [],
  "notes": [
    "6 commits"
  ]
}
$ DATALIB_DAG_PARAMS='{"repo": "/tmp"}' $p > /dev/null; echo "exit $?"
exit 1
```

The app runs it through `POST /api/probe`, with the source's `type` and params, then polls `GET /api/probe/<id>`. The poll's answer for `/tmp`: [[cite:httpprobe]]

```json
{
  "status": "failed",
  "failure": {
    "issue": "unknown",
    "detail": "fatal: not a git repository (or any of the parent directories): .git"
  }
}
```
