Remove the `sleep 20` from `git-commits`. Then turn `activity/weekly` off, commit to the repository, and sync:

```text
$ datalib-pipeline turn-off . activity/weekly --by you
turned off activity/weekly
$ datalib-pipeline sync . 2>/dev/null
activity/commits                 succeeded, changed its output
$ datalib-pipeline status .
off activity/weekly  by you
$ datalib-pipeline turn-on . activity/weekly
turned on activity/weekly, which you had turned off
$ sqlite3 system/supervisor.sqlite "select step, state from steps"
activity/commits|idle
activity/weekly|stale
```

- A turned-off step is left out of every request. It has no line in the report. [[cite:readme]]
- Turning a step off is a row in the `turned_off` table. A running step that is turned off is stopped. [[cite:readme]] [[cite:cli]]
- `turn-on` starts nothing. `activity/weekly` is now `stale`: out of date, with no open request that wants it. The next sync runs it. [[cite:readme]] [[cite:cli]]
