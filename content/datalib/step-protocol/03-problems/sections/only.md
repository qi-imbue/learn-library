A `covered` line of kind **`records`** covers the problems of one table: the scope keys `<table>:<id>`. With **`only`**, it covers exactly the ids it lists, and it counts even when the run fails. [[cite:protocol]] [[cite:step_problems]]

Print one for each repository right after checking it:

```sh
for repo in "$@"; do
  if git -C "$repo" rev-parse --git-dir > /dev/null 2>&1; then
    git -C "$repo" log --format='%H%x09%aI%x09%an' >> "$out/commits.tsv.new"
    heads="$heads $(git -C "$repo" rev-parse HEAD)"
  else
    printf '{"event":"problem","stage":"fetch","scope_kind":"entity","scope_key":"repo:%s",' "$repo"
    printf '"outcome":"dropped","reason":"not_found","sample":"not a git repository"}\n'
  fi
  printf '{"event":"covered","kind":"records","table":"repo","only":["%s"]}\n' "$repo"
done
```

The same failing sync now deletes the row for `web`, and `SELECT count(*) FROM problems` prints `0`.

Keep `{"kind":"all"}` after the loop. `only` never covers a path that was removed from the list, such as the mistyped `infar`. Only `all`, on a successful run, deletes that row.
