What happens next depends on the command that started the loop. [[cite:readme]]

- **`sync`** with no steps named reaches `activity/weekly`, which is due, so it runs in the same sync.
- **`serve`** opens a request of its own, rooted at the steps that need a run, without asking anyone. The `requests` table records it as opened by `upgrade`.
- **Any other command** does what it was asked, and says what is left:

```text
$ datalib-pipeline compact .
nothing to give back
datalib-pipeline: the upgrade is not finished: activity/weekly must run again before this version reads what it wrote. To finish it, run:
  datalib-pipeline sync /Users/you/dl-demo/root activity/weekly
$ datalib-pipeline status .
idle: no open requests, no steps turned off, nothing owed
```

`status` does not mention the unfinished upgrade. The prepare job stays open until `activity/weekly` has run, and the next loop's prepare pass picks it up. [[cite:readme]]
