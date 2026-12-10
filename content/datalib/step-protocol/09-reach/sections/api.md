A step that calls the local server (`token-server.py`, standing in for an API), saved as `system/bin/api-check`. It sends the token as a `Bearer` header when it has one, and prints the server's answer:

```python
#!/usr/bin/env python3
import json, os, urllib.request

params = json.loads(os.environ["DATALIB_DAG_PARAMS"])
token = os.environ.get(params["token_env_var"])
headers = {"Authorization": f"Bearer {token}"} if token else {}
req = urllib.request.Request("http://127.0.0.1:8765/", headers=headers)
print(urllib.request.urlopen(req).read().decode())
```

Its config entry names the variable that holds the token, and never the token itself:

```toml
[[steps]]
id = "activity/api"
command = "api-check"

[steps.params]
token_env_var = "API_TOKEN"
```

A line a step prints on stdout that is not a protocol event is kept as an `info` log line. [[cite:protocol]]
