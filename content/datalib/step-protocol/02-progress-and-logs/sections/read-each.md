`git-commits` now loops over its arguments, appending each repository's commits to one file:

```sh
#!/bin/sh
set -e
out="$DATALIB_DAG_STEP"
mkdir -p "$out"
: > "$out/commits.tsv.new"
heads=""
for repo in "$@"; do
  git -C "$repo" log --format='%H%x09%aI%x09%an' >> "$out/commits.tsv.new"
  heads="$heads $(git -C "$repo" rev-parse HEAD)"
done
mv "$out/commits.tsv.new" "$out/commits.tsv"
version=$(echo "$heads" | git hash-object --stdin)
echo "{\"event\":\"outcome\",\"outputs\":[{\"path\":\"$out\",\"version\":\"$version\"}]}"
```

- `: >` empties `commits.tsv.new` before the loop appends to it.
- The version is a hash of the five `HEAD` commits, in order. `git hash-object --stdin` prints the hash git would give that text.
- The same five `HEAD`s always give the same `commits.tsv`, so they give the same version. A new commit in any repository changes it. [[cite:protocol]]

`activity/weekly` reads `commits.tsv` as before and needs no change.
