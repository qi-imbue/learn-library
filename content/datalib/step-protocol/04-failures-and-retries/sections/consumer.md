A step that reads a failed input still runs, on what that input last committed. **`DATALIB_DAG_FAILED_INPUTS`** names the inputs whose last run did not succeed, one per line. [[cite:protocol]] Save as `system/bin/input-summary`:

```python
#!/usr/bin/env python3
import hashlib, json, os, pathlib

out = pathlib.Path(os.environ["DATALIB_DAG_STEP"])
inputs = os.environ["DATALIB_DAG_INPUTS"].split("\n")
failed = os.environ.get("DATALIB_DAG_FAILED_INPUTS", "").split("\n")
print(f"failed inputs: {failed}")

text = ""
for tree in inputs:
    tsv = sorted(pathlib.Path(tree).glob("*.tsv"))
    if not tsv:
        text += f"{tree}\tno data yet\n"
        continue
    rows = len(tsv[0].read_text().splitlines())
    note = "its last run failed" if tree in failed else "ok"
    text += f"{tree}\t{rows} rows\t{note}\n"
```

It ends as chapter 1's `weekly-activity` does: it writes `summary.tsv` through a `.new` file and reports a hash of the text.
