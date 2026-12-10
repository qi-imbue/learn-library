The fix is to let the signal set a flag, and nothing more:

```python
import signal

stop = False
def on_sigint(signum, frame):
    global stop
    stop = True
signal.signal(signal.SIGINT, on_sigint)
```

Add it after `tsv = …`, before `git` and `commit`.

- **The handler runs wherever the program happened to be** when the signal arrived: halfway through a line of `done`, or between writing `diffstat.tsv.new` and renaming it.
- **So never commit from the handler.** A commit made there can publish half a batch to every reader. [[cite:protocol]]
- The loop checks `stop` at a point it chose, where everything it holds is whole.
