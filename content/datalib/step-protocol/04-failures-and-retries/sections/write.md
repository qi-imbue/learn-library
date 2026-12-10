The rest of the first version writes the list the way chapter 1's steps write theirs:

```python
def write(rows):
    text = "".join(rows)
    out.mkdir(parents=True, exist_ok=True)
    (out / "builds.tsv.new").write_text(text)
    os.replace(out / "builds.tsv.new", out / "builds.tsv")
    version = hashlib.sha256(text.encode()).hexdigest()[:16]
    return {"path": str(out), "version": version}

rows, page, last = [], 1, 1
while page <= last:
    builds, last = get(page)
    rows += [f"{b['id']}\t{b['result']}\n" for b in builds]
    page += 1
print(json.dumps({"event": "outcome", "outputs": [write(rows)]}))
```

- Each line of `builds.tsv` is a build's id and its result, `passed` or `failed`.
- `write` commits by renaming a `.new` file, and returns the output with a hash of the text as its version.
