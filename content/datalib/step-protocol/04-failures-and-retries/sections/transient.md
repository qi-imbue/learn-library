When no HTTP answer comes at all, `urlopen` raises an `OSError`: the connection was refused or closed, the name did not resolve, or the request timed out. Classify that as `transient`:

```python
    except OSError as e:
        fail("transient", f"no answer from {api}: {e!r}")
```

`HTTPError` is a subclass of `OSError` too, so this clause goes after the `HTTPError` one.

**To trigger it**, restart the server with `--drop`, so that it closes each connection without replying:

```text
$ datalib-pipeline sync . activity/builds 2>/dev/null
activity/builds                  failed (transient, 3 attempts): step activity/builds exited with exit status: 1: no answer from http://127.0.0.1:8321: RemoteDisconnected('Remote end closed connection without response')
```

The attempts were 1.01 and 2.01 seconds apart, as for `rate_limited`. Stopping the server instead gives `Connection refused`, the same kind.
