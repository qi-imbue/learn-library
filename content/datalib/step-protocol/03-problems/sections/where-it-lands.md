A step with no store of its own keeps its problems in `problems.sqlite`, in its own folder. The runner writes that file from the step's `problem` lines. [[cite:protocol]] [[cite:step_problems]]

```text
$ ls activity/commits
commits.tsv	problems.sqlite
$ sqlite3 -header -column activity/commits/problems.sqlite \
    "SELECT stage, severity, outcome, reason, scope_key, sample FROM problems"
stage  severity  outcome  reason     scope_key                  sample
-----  --------  -------  ---------  -------------------------  --------------------
fetch  error     dropped  not_found  repo:/Users/you/src/infar  not a git repository
```

The runner fills the columns the line leaves out: [[cite:protocol]]

- `problem_uuid`, an id made from what names the problem: the source, the stage, the record, the field, the reason and the rule. A run that finds the same problem again makes the same id. [[cite:mutes]]
- `source_id`, the step's group: `activity`.
- `first_seen_at_utc` and `changed_at_utc`. A problem found again unchanged keeps both.
