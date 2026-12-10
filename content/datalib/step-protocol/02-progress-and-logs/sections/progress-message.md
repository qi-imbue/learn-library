A **`progress_message`** event is the step's own words for what it is doing: a phase, not a number. [[cite:protocol]] Add one at the top of the loop:

```sh
for repo in "$@"; do
  echo "{\"event\":\"progress_message\",\"step\":\"$out\",\"msg\":\"reading $repo\"}"
```

- The runner stores the newest message on the invocation's row, in the `msg` column of the `invocations` table. [[cite:runs_sink]]
- The Manage screen shows it in the step's Status cell. [[cite:manage]]
- The newest message stays after the step ends. After a successful sync, the row of `activity/commits` still reads `reading /Users/you/src/web`.
