`datalib-pipeline stop . <request-id>` asks one sync request to stop; `status` prints each open request's id. The runner sends **SIGINT** to each running step's process group, and SIGKILL fifteen seconds later. [[cite:protocol]]

A step should stop at its next consistent point, commit there, and exit 130. In Python:

```python
import signal
stopping = False
def on_sigint(*_):
    global stopping
    stopping = True
signal.signal(signal.SIGINT, on_sigint)
# In the loop: if stopping, break, commit what is done, then:
emit("outcome", failure="cancelled", outputs=[])
sys.exit(130)
```

Never commit from inside the signal handler. The runner also hands every step a pipe on **fd 3**; end-of-file on it means the runner is gone, even if it was killed outright. [[cite:protocol]]
