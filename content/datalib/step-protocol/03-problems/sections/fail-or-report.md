Start from chapter 1's pipeline. Its `activity/commits` step now reads several repositories, and one of the paths it is given is not a git repository. The repository was deleted, or the path was mistyped.

The step can handle that path in one of two ways:

1. **Fail.** It exits non-zero. No repository's new commits reach `commits.tsv`, and every step downstream waits.
2. **Report.** It skips the path, reads the rest, and succeeds. It also records a **problem**: one thing the step could not fully do, such as a record it could not fetch or a file it could not read. [[cite:protocol]]

A problem is a row of a table named `problems`. Every Datalib store carries the same table. [[cite:protocol]] The row stays until a later run finds that the problem is gone.

This chapter builds the second way.
