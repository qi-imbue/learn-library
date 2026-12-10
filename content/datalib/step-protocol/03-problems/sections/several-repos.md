The step's `command` in `config.toml` lists five repositories. The fourth is mistyped:

```toml
[[steps]]
id = "activity/commits"
command = """git-commits \
  /Users/you/src/app \
  /Users/you/src/api \
  /Users/you/src/docs \
  /Users/you/src/infar \
  /Users/you/src/web"""
```

In a TOML `"""` string, a backslash at the end of a line removes the line break and the indentation after it. [[cite:toml]]

`git-commits` loops over its arguments and appends each repository's commits to `commits.tsv.new`:

```sh
for repo in "$@"; do
  git -C "$repo" log --format='%H%x09%aI%x09%an' >> "$out/commits.tsv.new"
  heads="$heads $(git -C "$repo" rev-parse HEAD)"
done
```

Its version is a hash of the five `HEAD`s: `version=$(echo "$heads" | git hash-object --stdin)`. The rest of the program is chapter 1's.
