Add `"collect"` and `"compact"` to `weekly-activity`'s `verbs`, and compact the library:

```text
$ datalib-pipeline compact .
activity/weekly                          118.8 KB → 12.3 KB
in all                                   118.8 KB → 12.3 KB
```

- `compact` writes a compaction job, and the loop sends the verb to every step whose program takes it. [[cite:readme]]
- It sends `--collect`. With `--drop-old-versions-on-derived-data`, it sends `--compact`. [[cite:cli]]
- The printed sizes measure each step's tree as a directory, not the `store_bytes` the step reported. [[cite:readme]]
- The job's row for `activity/weekly` in the `job_steps` table keeps the reported sizes: `before_bytes` 118784, `after_bytes` 12288. [[cite:readme]]
- No step that reads a step being compacted runs until the compaction ends. [[cite:protocol]]

The loop also opens a compaction of its own after an upgrade's re-runs. It covers every re-run step that takes `--compact`, and the job records it as opened by `upgrade`. [[cite:readme]]
