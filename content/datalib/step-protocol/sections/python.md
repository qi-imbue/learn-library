Save as `system/bin/count-words`, and `chmod +x` it:

```python
#!/usr/bin/env python3
import hashlib, json, os, pathlib

out = pathlib.Path(os.environ["DATALIB_DAG_STEP"])
notes = pathlib.Path(os.environ["DATALIB_DAG_INPUTS"].split("\n")[0], "notes")
params = json.loads(os.environ.get("DATALIB_DAG_PARAMS", "{}"))

counts = {}
for f in sorted(notes.glob("*.md")):
    for word in f.read_text().lower().replace(".", "").split():
        if len(word) >= params.get("min_length", 1):
            counts[word] = counts.get(word, 0) + 1

text = "".join(f"{w}\t{n}\n" for w, n in sorted(counts.items()))
out.mkdir(parents=True, exist_ok=True)
(out / "counts.tsv.new").write_text(text)
os.replace(out / "counts.tsv.new", out / "counts.tsv")
version = hashlib.sha256(text.encode()).hexdigest()[:16]
print(json.dumps({"event": "outcome",
                  "outputs": [{"path": str(out), "version": version}]}))
```
