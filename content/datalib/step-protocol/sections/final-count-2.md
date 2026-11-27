```python
notes = pathlib.Path(os.environ["DATALIB_DAG_INPUTS"].split("\n")[0], "notes")
files = sorted(notes.glob("*.md"))
emit("progress_length", total=len(files))
counts = {}
for f in files:
    try:
        text = f.read_text()
    except UnicodeDecodeError:
        emit("problem", stage="parse", scope_kind="entity", scope_key=f"file:{f.name}",
             outcome="dropped", reason="undeserializable", severity="warning",
             sample="not UTF-8")
        text = ""
    for word in text.lower().replace(".", "").split():
        if len(word) >= min_length:
            counts[word] = counts.get(word, 0) + 1
    emit("progress_inc", delta=1)
emit("covered", kind="all")
emit("metric", name="items", value=len(counts))

text = "".join(f"{w}\t{n}\n" for w, n in sorted(counts.items()))
out.mkdir(parents=True, exist_ok=True)
(out / "counts.tsv.new").write_text(text)
os.replace(out / "counts.tsv.new", out / "counts.tsv")
version = hashlib.sha256(text.encode()).hexdigest()[:16]
emit("outcome", outputs=[{"path": str(out), "version": version}])
```