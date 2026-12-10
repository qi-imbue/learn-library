Save this as `system/bin/count-by`, and `chmod +x` it. It is `weekly-activity` from chapter 1 with a different key:

```python
#!/usr/bin/env python3
import datetime, hashlib, json, os, pathlib, sys, time

field = sys.argv[1]   # "author" or "hour"
out = pathlib.Path(os.environ["DATALIB_DAG_STEP"])
commits = pathlib.Path(os.environ["DATALIB_DAG_INPUTS"].split("\n")[0], "commits.tsv")

counts = {}
for line in commits.read_text().splitlines():
    sha, when, author = line.split("\t")
    key = author if field == "author" else f"{datetime.datetime.fromisoformat(when).hour:02d}"
    counts[key] = counts.get(key, 0) + 1
time.sleep(2)   # stands in for real work, so that the overlap shows

text = "".join(f"{k}\t{n}\n" for k, n in sorted(counts.items()))
out.mkdir(parents=True, exist_ok=True)
(out / "counts.tsv.new").write_text(text)
os.replace(out / "counts.tsv.new", out / "counts.tsv")
version = hashlib.sha256(text.encode()).hexdigest()[:16]
print(json.dumps({"event": "outcome",
                  "outputs": [{"path": str(out), "version": version}]}))
```
