```python
#!/usr/bin/env python3
import hashlib, json, os, pathlib, shutil, sys

out = pathlib.Path(os.environ["DATALIB_DAG_STEP"])
params = json.loads(os.environ.get("DATALIB_DAG_PARAMS", "{}"))
min_length = params.get("min_length", 1)
verb = sys.argv[1] if len(sys.argv) > 1 else None

def emit(event, **fields):
    print(json.dumps({"event": event, "step": "", **fields}), flush=True)

if verb == "--check":
    if not isinstance(min_length, int):
        sys.exit("min_length must be a whole number")
    sys.exit(0)
if verb == "--reset":
    shutil.rmtree(out, ignore_errors=True)
    sys.exit(0)
```

Continued on the next step.
