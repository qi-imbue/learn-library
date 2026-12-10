The rest reads every note and writes the index:

```python
def put(name, text):
    (out / f"{name}.new").write_text(text)
    os.replace(out / f"{name}.new", out / name)

out = pathlib.Path(os.environ["DATALIB_DAG_STEP"])
src = os.environ["DATALIB_DAG_INPUTS"].split("\n")[0]
time.sleep(float(os.environ.get("BACKLINKS_SLEEP", "0")))
print("DATALIB_READS =", os.environ.get("DATALIB_READS"), flush=True)
with Store(f"{src}/entities.doltlite_db") as store:
    notes = store.query("SELECT id, text FROM markdown_files")
    [(head,)] = store.query("SELECT dolt_hashof('main')")
print(f"read {len(notes)} notes at {head[:8]}", flush=True)
links = {note: targets(note, text) for note, text in notes}

text = "".join(f"{t}\t{n}\n" for n, ts in sorted(links.items()) for t in ts)
out.mkdir(parents=True, exist_ok=True)
put("backlinks.tsv", text)
version = hashlib.sha256(text.encode()).hexdigest()[:16]
print(json.dumps({"event": "outcome", "outputs": [{"path": str(out), "version": version}]}))
```

- It opens the store's latest state, `main`, and logs which commit that was.
- `BACKLINKS_SLEEP` makes it wait before reading. It exists only to make overlaps visible in this chapter. The `DATALIB_READS` line is for a later level.
- Each line of `backlinks.tsv` is a note's title, a tab, and a note that links to it. The version is a hash of that text, as in chapter 1's `weekly-activity`.
