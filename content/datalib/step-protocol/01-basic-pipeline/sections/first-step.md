Save this as `~/dl-demo/root/system/bin/git-commits`, and `chmod +x` it:

```sh
#!/bin/sh
set -e
repo="$1"
out="$DATALIB_DAG_STEP"
mkdir -p "$out"
git -C "$repo" log --format='%H%x09%aI%x09%an' > "$out/commits.tsv.new"
mv "$out/commits.tsv.new" "$out/commits.tsv"
```

- `$1` is the repository, given on the command line.
- `DATALIB_DAG_STEP` is the step's id, which is also the folder it writes. The working directory is the data root, so the relative path lands in the right place. [[cite:protocol]]
- Each line of `commits.tsv` is a commit's hash, its author date and its author, separated by tabs.
