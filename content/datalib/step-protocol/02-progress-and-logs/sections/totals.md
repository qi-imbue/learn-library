A step can report any number of its own with a **`metric`** event. Its `value` is always the **current total**, never the change since the last event. [[cite:protocol]]

Count the commits read so far, and send the running total after each repository. These four lines replace the `git log` line in the loop:

```sh
  git -C "$repo" log --format='%H%x09%aI%x09%an' > "$out/one.tsv"
  cat "$out/one.tsv" >> "$out/commits.tsv.new"
  total=$((total + $(wc -l < "$out/one.tsv")))
  echo "{\"event\":\"metric\",\"step\":\"$out\",\"name\":\"commits_read_total\",\"value\":$total}"
```

`total=0` goes before the loop, and `rm "$out/one.tsv"` after it.

The runner keeps only the newest value of each metric. [[cite:protocol]] With totals, that loses nothing: the newest total says everything the earlier ones said. With deltas, every dropped event would be lost work.
