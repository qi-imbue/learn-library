The step can stop itself and its children the same way the runner does, with one call:

```python
os.kill(0, signal.SIGINT)
```

**Process id 0 means "every process in my own process group".** Since the runner made the step the leader of its own group, that is the step and the children it started. [[cite:protocol]]

- The step's own handler sets `stop`, and the loop ends at its next consistent point.
- `git show`, if running, dies of the signal, and the check from the last level treats that as a stop.

The next level uses this when the step notices that the runner is gone.

A child is reached only while it is in the group. The SIGKILL at the end of the grace reaches anything still in it, even after the step itself exited. So stop the children before exiting, rather than leaving them behind. [[cite:protocol]]
