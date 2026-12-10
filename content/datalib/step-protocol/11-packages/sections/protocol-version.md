`step_protocol = 1` in the manifest says which version of the step protocol the programs were written against. `docs/dev/step_protocol.md` describes version 1. [[cite:protocol]] [[cite:manifest]]

Write it, so a later Datalib that changes the protocol can tell which programs expect the old one. Nothing reads it yet. A copy of the manifest saying `step_protocol = 99` is looked up without complaint (the lookup call is two levels on):

```text
$ curl -s -H "Authorization: Bearer $TOKEN" $BASE/api/packages/lookup \
    --json '{"source":"file:///Users/you/a.toml"}' | jq '.manifest | {name, version, step_protocol}'
{
  "name": "Git activity",
  "version": "0.2.0",
  "step_protocol": 99
}
```

The field that is checked is `schema`, the version of the manifest's own format. A manifest whose `schema` is not 1 is refused, as is one that names a function outside the three: [[cite:manifest]]

> source "git_activity": function "weekly" is not one a package source runs (ingest, render_markdown, render_time_series)
