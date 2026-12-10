The `incomplete` outcome carried `outputs`, as a success does:

```json
{
  "event": "outcome",
  "failure": "incomplete",
  "outputs": [{"path": "activity/builds", "version": "cee4c42b0ab63424"}]
}
```

- **`outputs` on a failure reports what the step did commit.** The runner records the version, and the steps that read `activity/builds` read it now. [[cite:protocol]]
- **`builds.tsv` holds the 200 rows** until a later run gets all five pages and replaces them.
- **A failure that reports nothing moves nothing.** The runner cannot know the tree is whole, so it keeps the version it had. [[cite:protocol]] The `rate_limited` and `transient` failures above sent `outputs: []`, so they gave the steps that read `activity/builds` no new version to run for.

Report a version on failure only when what is on disk is a correct state, as `write`'s rename makes it here.
