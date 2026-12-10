The quota can also run out partway: pages 1 and 2 arrive, and page 3 gets `429`. The step then holds 200 good rows. Retrying would throw them away and ask for page 1 again.

So the step commits what it got and ends **`incomplete`**: it gave up with work still owed. The runner does not retry it. [[cite:protocol]] Replace the `rate_limited` line with:

```python
        if e.code == 429:
            if not rows:
                fail("rate_limited", "HTTP 429: too many requests")
            msg = f"HTTP 429 after {page - 1} of {last} pages"
            fail("incomplete", msg, [write(rows)])
```

And report, after each page, how many pages are left, as the **`queued`** metric:

```python
    emit(event="metric", name="queued", value=last - page)
```

A `metric` is a current value, not a change: the runner keeps the newest one. [[cite:protocol]]
