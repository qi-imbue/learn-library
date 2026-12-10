In the loop, check the flag before each commit's `git show`:

```python
for i, sha in enumerate(todo):
    if stop:
        break
    r = git("show", "--numstat", "--format=", sha)
```

The top of the loop is a **consistent point**: every line in `done` is a whole commit's line. Stopping there and committing `done` publishes only whole lines.

The step commits right away, not at the next multiple of 500. Rule 3 of chapter 1 says a commit must be a correct state. It does not say a commit must be a full batch. [[cite:protocol]]
