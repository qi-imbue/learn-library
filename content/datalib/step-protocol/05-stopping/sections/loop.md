The rest reads what an earlier run committed, skips those commits, and commits every 500:

```python
done = tsv.read_text() if tsv.exists() else ""
seen = {line.split("\t")[0] for line in done.splitlines()}
todo = [c for c in git("rev-list", "HEAD").stdout.split() if c not in seen]
print(f"{len(seen)} commits already done, {len(todo)} to do")

for i, sha in enumerate(todo):
    r = git("show", "--numstat", "--format=", sha)
    if r.returncode != 0:
        sys.exit(r.stderr)
    stats = [line.split("\t", 2) for line in r.stdout.splitlines() if line]
    added = sum(int(a) for a, d, f in stats if a != "-")
    deleted = sum(int(d) for a, d, f in stats if d != "-")
    done += f"{sha}\t{added}\t{deleted}\t{len(stats)}\n"
    if (i + 1) % 500 == 0:
        commit(done)

print(json.dumps({"event": "outcome", "outputs": commit(done)}))
```

Each line of `diffstat.tsv` is a commit's hash, lines added, lines deleted, and files changed. Reading `seen` back is what lets a later run resume.
