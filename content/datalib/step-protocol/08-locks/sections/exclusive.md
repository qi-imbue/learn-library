Some steps should run alone. `activity/churn` reads every change of every commit, which on a large repository takes a lot of memory. Save it as `system/bin/git-churn`:

```sh
#!/bin/sh
set -e
repo="$1"
out="$DATALIB_DAG_STEP"
mkdir -p "$out"
git -C "$repo" log --numstat --format='commit %H' > "$out/churn.txt.new"
mv "$out/churn.txt.new" "$out/churn.txt"
sleep 2   # stands in for a large repository's cost
version=$(shasum -a 256 "$out/churn.txt" | cut -c1-16)
echo "{\"event\":\"outcome\",\"outputs\":[{\"path\":\"$out\",\"version\":\"$version\"}]}"
```

Its config entry holds `cpu` **exclusive**:

```toml
[[steps]]
id = "activity/churn"
command = "git-churn /Users/you/src/project"
inputs = ["activity/commits"]
locks = { cpu = "exclusive" }
```

`activity/commits` is its input only so that it runs again when the repository moves.
