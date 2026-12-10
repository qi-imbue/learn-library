A reader should find an empty output after a reset, not a missing one. Teach `git-commits` the verb. The runner appends it after the command's own words, so it arrives as `$2`:

```sh
if [ "$2" = --reset ]; then
  : > "$out/commits.tsv"
  echo "{\"event\":\"outcome\",\"outputs\":[{\"path\":\"$out\",\"version\":\"empty\"}]}"
  exit 0
fi
```

Put it after `mkdir -p "$out"`, and declare it:

```toml
[[programs]]
command = "git-commits"
verbs = ["reset"]
```

Given `--reset`, a step empties its tree and does nothing else. [[cite:protocol]] The version it reports becomes the step's recorded version. [[cite:protocol]] Every empty `commits.tsv` is the same, so a fixed string is a correct version for it.
