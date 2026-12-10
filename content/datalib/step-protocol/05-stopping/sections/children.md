`git show` runs as a child of the step, in the step's process group. So the runner's SIGINT reaches it too: [[cite:protocol]]

```diagram
{ "type": "svg", "src": "assets/process-group.svg" }
```

Often the signal lands while `git show` is running. `git` then dies of it, and `subprocess.run` returns `-2`: killed by signal 2, SIGINT. A version of the step that printed the code saw `-2` in four of five stops.

So a failed child is not an error when `stop` is set. Check the flag before treating it as one:

```python
    if r.returncode != 0:
        if stop:
            break
        sys.exit(r.stderr)
```
