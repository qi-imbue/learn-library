What `diffstat` does, from the moment a stop reaches it:

1. **The SIGINT handler sets `stop`**, and nothing else.
2. **`git show`, if running, dies of the same SIGINT**, since it is in the step's process group. The loop treats that as a stop, not an error.
3. **The loop stops at its next consistent point**, the top of the loop, and commits `done` through a rename.
4. **The step prints an outcome line with `failure: cancelled` and the version it committed**, then exits 130.
5. **The next run reads `diffstat.tsv` back** and carries on from the next commit.

Two other cases:

- **The runner died**: end-of-file on fd 3, and the step sends SIGINT to its own group.
- **The step ignores the SIGINT**: SIGKILL to the group after 15 seconds, and only the last batch commit survives. [[cite:readme]]
