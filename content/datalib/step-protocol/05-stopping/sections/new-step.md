Start from chapter 1's pipeline: `activity/commits` and `activity/weekly`. This chapter adds one step, **`activity/diffstat`**, which records how many lines each commit added and deleted.

It runs `git show --numstat` once per commit. Each run prints one line per file the commit changed: lines added, lines deleted, the path.

The examples point it at a repository with 7,563 commits. At about 16 ms per `git show`, a full run takes two minutes. That is long enough to stop it partway.
