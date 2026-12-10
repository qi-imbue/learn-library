The runner keeps a queue for each consumer, with no store opened to measure it. It is the metric `queued{from=notes/import}` on `notes/backlinks`. Each checkpoint's `rows` adds to it. [[cite:protocol]]

Until the consumer's process ends, the queue stands at the seal's size, with no ETA. A step that reads a large seal for a long time should say how far it has got, with a `read` metric. [[cite:protocol]] In `backlinks`, the loop becomes:

```python
for n, (old, new, text) in enumerate(rows, 1):
    links.pop(old, None)
    if new is not None:
        links[new] = targets(new, text)
    if n % 1000 == 0 or n == len(rows):
        print(json.dumps({"event": "metric", "step": "", "name": "read",
                          "labels": {"from": src}, "value": n}), flush=True)
```

- `value` is the rows of that producer's output this process has read, from zero in each process. [[cite:protocol]]
- The `from` label names the producer's step id. [[cite:protocol]]
- Count in the producer's unit, the one its checkpoints' `rows` count: here, notes. [[cite:protocol]]
