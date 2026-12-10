The first version of `system/bin/ci-builds` (Python) fetches one page at a time:

```python
#!/usr/bin/env python3
import hashlib, json, os, pathlib, urllib.request

out = pathlib.Path(os.environ["DATALIB_DAG_STEP"])
params = json.loads(os.environ["DATALIB_DAG_PARAMS"])
api = params["api"]
token_var = params.get("token_env_var", "")
token = os.environ.get(token_var, "")

def get(page):
    url = f"{api}/projects/{params['project']}/builds?page={page}"
    headers = {"Authorization": f"Bearer {token}"} if token else {}
    req = urllib.request.Request(url, headers=headers)
    with urllib.request.urlopen(req, timeout=30) as r:
        body = json.load(r)
        return body["builds"], body["last_page"]
```

- `get` returns one page of builds and the number of the last page.
- The token's value never goes in the config. The param `token_env_var` names the environment variable that holds it. [[cite:protocol]]
