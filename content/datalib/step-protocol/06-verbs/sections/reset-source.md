A step with no inputs is not run again after a reset. Only the steps that read it run. [[cite:protocol]] Reset `activity/commits`:

```text
$ datalib-pipeline reset . activity/commits
$ echo $?
0
$ ls activity/commits
ls: activity/commits: No such file or directory
```

Its stderr shows that `activity/weekly` ran at once, and failed:

```text
FileNotFoundError: [Errno 2] No such file or directory: 'activity/commits/commits.tsv'
```

- The reset reported no version, so the runner recorded a new one for `activity/commits`. `activity/weekly`'s input version moved, so it ran. [[cite:protocol]]
- `reset` still exited 0.
- The next `sync` runs `git-commits` and writes `commits.tsv` again. `activity/weekly` is then skipped: its last success read the same `HEAD`, and its failed run did not touch `weekly.tsv`.
