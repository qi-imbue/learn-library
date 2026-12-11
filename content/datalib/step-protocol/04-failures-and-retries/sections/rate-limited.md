A service that gets too many requests answers **`429 Too Many Requests`**, often with a `Retry-After` header saying how many seconds to wait. [[cite:rfc6585]] Wrap the call to `get` in the loop, and classify that answer as `rate_limited`:

```python
    try:
        builds, last = get(page)
    except urllib.error.HTTPError as e:
        if e.code == 429:
            fail("rate_limited", "HTTP 429: too many requests")
        raise
```

Any other HTTP error is re-raised, and stays `data`.

**To trigger it**, restart the server with no requests to give:

```sh
python3 ~/dl-demo/system/bin/ci-server --quota 0
```
