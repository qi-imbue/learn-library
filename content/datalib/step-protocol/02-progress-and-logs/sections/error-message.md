When a step exits non-zero, its last few stderr lines become the step's **error message**. [[cite:protocol]]

The failure from the path that does not exist, `/Users/you/src/old-tools`:

```text
$ datalib-pipeline sync . 2>/dev/null
activity/commits    failed (data): step activity/commits exited with exit status: 128:
                    fatal: cannot change to '/Users/you/src/old-tools': No such file or directory
activity/weekly     skipped_up_to_date
```

- `git` printed the `fatal:` line on stderr. `set -e` made the script exit with git's status, 128.
- The message puts the cause first: the last unbroken run of error lines. The warnings and plain lines around it follow. [[cite:subprocess]]
- The runner also writes the message as the step's last log line, at `error` level. A double-click on the Manage row opens the log at that line. [[cite:protocol]]
- In the run store, the home folder is written `~`: `fatal: cannot change to '~/src/old-tools'`. [[cite:logging]]

Chapter 3 makes the step skip such a path and report it instead of failing.
