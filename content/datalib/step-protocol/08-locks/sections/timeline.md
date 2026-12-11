Every event `sync` writes to stderr carries a `ts`: the time the runner wrote the line. [[cite:events]] Two of chapter 1's events mark a step's process:

- `invocation_start`, written when the runner starts the step's process;
- `invocation_end`, written when that process has exited.

Save this filter as `~/dl-demo/system/bin/timeline`, and `chmod +x` it:

```sh
#!/bin/sh
# Prints when each step started and ended, from sync's stderr events.
jq -rR 'fromjson? | select(.event == "invocation_start" or .event == "invocation_end")
        | "\(.ts[11:21])  \(.event[11:] | . + " " * (6 - length))  \(.step)"'
```

Then pipe `sync`'s stderr into it, and send its stdout away:

```sh
datalib-pipeline sync . 2>&1 >/dev/null | system/bin/timeline
```

Two steps ran at the same time when one's `start` comes before the other's `end`.
