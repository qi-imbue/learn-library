If the runner itself dies, by SIGKILL or the out-of-memory killer, it sends no SIGINT. The step would carry on with nobody recording how it ends.

Every step is handed a pipe on **file descriptor 3**. The runner holds its write end for exactly as long as it lives, so **end-of-file on fd 3 means the runner is gone**. [[cite:protocol]] `DATALIB_PARENT_PIPE` holds the descriptor's number. Add after the handler:

```python
import threading

def watch_runner():
    os.read(int(os.environ["DATALIB_PARENT_PIPE"]), 1)
    os.kill(0, signal.SIGINT)
threading.Thread(target=watch_runner, daemon=True).start()
```

- The runner never writes to the pipe, so `os.read` returns only at end-of-file.
- Then the thread signals the whole group, and the step stops as it does for a stop.
- fd 3 is a separate pipe, not stdin, because stdin is `/dev/null`. [[cite:protocol]]
