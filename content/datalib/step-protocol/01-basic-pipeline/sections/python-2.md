The rest of `weekly-activity` counts, writes, and reports a hash of what it wrote:

```python
weeks = {}
for line in commits.read_text().splitlines():
    sha, when, author = line.split("\t")
    if author in exclude:
        continue
    year, week, _ = datetime.datetime.fromisoformat(when).isocalendar()
    key = f"{year}-W{week:02d}"
    weeks[key] = weeks.get(key, 0) + 1

text = "".join(f"{w}\t{n}\n" for w, n in sorted(weeks.items()))
out.mkdir(parents=True, exist_ok=True)
(out / "weekly.tsv.new").write_text(text)
os.replace(out / "weekly.tsv.new", out / "weekly.tsv")
version = hashlib.sha256(text.encode()).hexdigest()[:16]
print(json.dumps({"event": "outcome",
                  "outputs": [{"path": str(out), "version": version}]}))
```

The version is a hash of `weekly.tsv`'s text, so it changes exactly when the file does.
