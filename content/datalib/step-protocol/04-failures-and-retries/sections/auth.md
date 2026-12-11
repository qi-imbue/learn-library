A service answers `401 Unauthorized` to a token it does not accept. A retry sends the same token again, so this is `auth`. Add it first in the `except` clause:

```python
        if e.code == 401:
            hint = f"Set ${token_var} to a valid token for {api}"
            emit(event="hint", msg=hint)
            fail("auth", f"HTTP 401 from {api}")
```

**To trigger it**, start the server with a token, and give the step a different one through the variable that `token_env_var` names:

```text
$ python3 ~/dl-demo/system/bin/ci-server --token s3cret         # second terminal
$ CI_TOKEN=wrong datalib-pipeline sync . activity/builds 2>sync.err
activity/builds                  failed (auth): step activity/builds exited with exit status: 1: HTTP 401 from http://127.0.0.1:8321
```

One attempt, then the step fails. [[cite:outcome]]
