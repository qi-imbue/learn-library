`datalib-pipeline reset . notes/count` empties what a step wrote, so its next run starts from nothing. [[cite:protocol]]

- `count-words` declares `reset`, so it is started with `--reset`, and deletes its own tree.
- A step whose program does not declare it has its tree deleted by the runner.

Either way, the runner records the step as never having succeeded. It then syncs what reads the reset step. A step that reads an input, like `notes/count`, is rebuilt at once. The event stream on stderr shows both processes:

```text
{…,"event":"invocation_start","step":"notes/count",…,"verb":"reset",…}
{…,"event":"invocation_start","step":"notes/count",…,"requests":[…],…}
```

A reset download is not fetched again until someone syncs it. [[cite:protocol]]
