The whole of `git-commits`:

```sh
#!/bin/sh
set -e
out="$DATALIB_DAG_STEP"
mkdir -p "$out"
: > "$out/commits.tsv.new"
heads=""
total=0
echo "{\"event\":\"progress_length\",\"step\":\"$out\",\"total\":$#}"
for repo in "$@"; do
  echo "{\"event\":\"progress_message\",\"step\":\"$out\",\"msg\":\"reading $repo\"}"
  git -C "$repo" log --format='%H%x09%aI%x09%an' > "$out/one.tsv"
  cat "$out/one.tsv" >> "$out/commits.tsv.new"
  total=$((total + $(wc -l < "$out/one.tsv")))
  echo "{\"event\":\"metric\",\"step\":\"$out\",\"name\":\"commits_read_total\",\"value\":$total}"
  heads="$heads $(git -C "$repo" rev-parse HEAD)"
  echo "{\"event\":\"progress_inc\",\"step\":\"$out\",\"delta\":1}"
done
rm "$out/one.tsv"
mv "$out/commits.tsv.new" "$out/commits.tsv"
echo "{\"event\":\"metric\",\"step\":\"$out\",\"name\":\"items\",\"value\":$total}"
printf '{"event":"log","step":"%s","level":"info","msg":"read every repository",' "$out"
printf '"fields":{"repos":%d,"commits":%d}}\n' "$#" "$total"
version=$(echo "$heads" | git hash-object --stdin)
echo "{\"event\":\"outcome\",\"outputs\":[{\"path\":\"$out\",\"version\":\"$version\"}]}"
```
