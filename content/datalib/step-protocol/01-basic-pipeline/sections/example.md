The pipeline in this chapter answers one question about a git repository: **how many commits landed each week?**

It is two steps, because the question has two parts with different costs:

1. **`activity/commits`** runs `git log` and writes every commit to a file. It reads the repository, so it has to run on every sync to notice new commits.
2. **`activity/weekly`** turns that file into one count per week. It only needs to run when the list of commits changed.

The runner can skip the second step only if the first one says whether its output changed. That is the core of the protocol, and this chapter builds up to it.
