The first version of `system/bin/diffstat` (Python) starts like this:

```python
#!/usr/bin/env python3
import hashlib, json, os, pathlib, subprocess, sys

repo = sys.argv[1]
out = pathlib.Path(os.environ["DATALIB_DAG_STEP"])
tsv = out / "diffstat.tsv"

def git(*args):
    return subprocess.run(["git", "-C", repo, *args], capture_output=True, text=True)

def commit(text):
    out.mkdir(parents=True, exist_ok=True)
    (out / "diffstat.tsv.new").write_text(text)
    os.replace(out / "diffstat.tsv.new", tsv)
    version = hashlib.sha256(text.encode()).hexdigest()[:16]
    return [{"path": str(out), "version": version}]
```

`commit` writes the whole of `diffstat.tsv` through a `.new` file and a rename, as chapter 1's steps do. It returns the output with a hash of the text as its version.
