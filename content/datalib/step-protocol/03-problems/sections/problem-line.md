A step reports a problem by printing a **`problem`** line on stdout. Check each path before reading it, and skip it with a problem line if it is not a repository:

```sh
for repo in "$@"; do
  if ! git -C "$repo" rev-parse --git-dir > /dev/null 2>&1; then
    printf '{"event":"problem","stage":"fetch","scope_kind":"entity","scope_key":"repo:%s",' "$repo"
    printf '"outcome":"dropped","reason":"not_found","sample":"not a git repository"}\n'
    continue
  fi
  git -C "$repo" log --format='%H%x09%aI%x09%an' >> "$out/commits.tsv.new"
  heads="$heads $(git -C "$repo" rev-parse HEAD)"
done
```

- `git rev-parse --git-dir` exits non-zero outside a git repository.
- The two `printf` calls write one line. Inside single quotes, the JSON needs no escaping.

```text
$ datalib-pipeline sync . 2>/dev/null
activity/commits                 succeeded, changed its output
activity/weekly                  succeeded, changed its output
```

The other four repositories reach `commits.tsv`, and `activity/weekly` counts them.
