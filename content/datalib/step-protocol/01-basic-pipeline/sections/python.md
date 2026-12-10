The second step reads `commits.tsv` and counts commits per ISO week. Save it as `system/bin/weekly-activity`, and `chmod +x` it:

```python
#!/usr/bin/env python3
import datetime, hashlib, json, os, pathlib

out = pathlib.Path(os.environ["DATALIB_DAG_STEP"])
commits = pathlib.Path(os.environ["DATALIB_DAG_INPUTS"].split("\n")[0], "commits.tsv")
params = json.loads(os.environ.get("DATALIB_DAG_PARAMS", "{}"))
exclude = set(params.get("exclude_authors", []))
```

- `DATALIB_DAG_INPUTS` names the trees of the steps it reads, one per line. It has one input.
- `DATALIB_DAG_PARAMS` is unset when the step has no `params`, hence the `{}` default. [[cite:protocol]]
