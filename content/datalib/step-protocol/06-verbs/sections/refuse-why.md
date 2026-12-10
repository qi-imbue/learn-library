Without `"failure": "incompatible"`, the same exit is an ordinary failed `--prepare`. The runner reports it, and the step stays on.

Take the `outcome(failure="incompatible")` line out, make a new commit, and sync:

```text
$ datalib-pipeline sync . 2>/dev/null
activity/commits                 succeeded, changed its output
activity/weekly                  succeeded, changed its output
$ sqlite3 activity/weekly/weekly.sqlite "pragma user_version"
2
```

The sync's stderr ended with `could not prepare activity/weekly: … weekly.sqlite is in shape 3`. The input moved, so `activity/weekly` ran anyway. Its run replaced the newer program's shape-3 table with a shape-2 one.

`incompatible` is what keeps a program from overwriting data that a newer version of itself wrote.
