A step names its failure in the **outcome line**, the same event that reports its version on success, with a `failure` key, and then exits non-zero: [[cite:protocol]]

```json
{
  "event": "outcome",
  "failure": "rate_limited",
  "outputs": []
}
```

Add two helpers to `ci-builds`, after `write`, and add `sys` and `urllib.error` to its imports:

```python
def emit(**event):
    print(json.dumps({"step": str(out), **event}), flush=True)

def fail(kind, msg, outputs=[]):
    print(msg, file=sys.stderr)
    emit(event="outcome", failure=kind, outputs=outputs)
    sys.exit(1)
```

- `fail` prints one line to stderr, which becomes the error message, then the outcome line, then exits 1.
- **Every event but the outcome needs a `step` key.** The runner replaces its value with the real step id. A `metric` or `hint` line without it is kept as a plain log line, not read as an event. [[cite:protocol]]
