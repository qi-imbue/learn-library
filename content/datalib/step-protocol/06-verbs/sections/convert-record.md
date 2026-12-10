The runner records the version that `--prepare` reported as the step's output version. The `sinks` table of `system/supervisor.sqlite` holds it, after the step's fingerprint: [[cite:readme]]

```text
$ sqlite3 system/supervisor.sqlite "select * from sinks"
activity/commits|cb720f05…:3b4ee36f4ef37a071d7a82905a699b31f10956a0
activity/weekly|23194953…:e1bcef54d9b23367
```

Before the sync, `activity/weekly`'s entry ended `e4dc9d8bf66060c6`, the hash of `weekly.tsv`.

- The step keeps its last success, so it was not run. [[cite:protocol]]
- Its version moved. A step that read `activity/weekly` would now run, and read `weekly.sqlite`. [[cite:protocol]]
- The next start runs `--prepare` again. It finds no `weekly.tsv`, and exits.
