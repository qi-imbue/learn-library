The manifest's `probe = "bin/probe-git"` names the program that answers the "Check connection" button on the "Add source" form. A **probe** is not a step: the runner never starts it, and the app runs it once per click. [[cite:protocol]]

`bin/probe-git`:

```python
#!/usr/bin/env python3
import json, os, subprocess, sys

repo = json.loads(os.environ["DATALIB_DAG_PARAMS"])["repo"]
git = subprocess.run(["git", "-C", repo, "rev-list", "--count", "HEAD"],
                     capture_output=True, text=True)
if git.returncode != 0:
    print(json.dumps({"failure": {"issue": "unknown", "detail": git.stderr.strip()}}))
    sys.exit(1)
print(json.dumps({"mode": "local",
                  "account": {"id": repo, "message_estimate": int(git.stdout)},
                  "items": [], "notes": [f"{git.stdout.strip()} commits"]}))
```

- It gets the form's values as the ingest's params, in `DATALIB_DAG_PARAMS`, and runs in the data root. [[cite:protocol]]
- It owes one JSON object on stdout. On success, exit 0 with `mode`, `account`, `items` and `notes`. [[cite:protocol]]
- On failure, exit non-zero with `{"failure": {"issue": …, "detail": …}}`. `issue` is one of a fixed set of kinds, such as `rejected`, `unreachable` or `unknown`. [[cite:protocol]] [[cite:issue]]
