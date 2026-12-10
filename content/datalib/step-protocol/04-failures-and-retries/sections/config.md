Append to `config.toml`:

```toml
[[steps]]
id = "activity/builds"
command = "ci-builds"

[steps.params]
api = "http://127.0.0.1:8321"
project = "demo"
token_env_var = "CI_TOKEN"
```

With `ci-server` running:

```text
$ datalib-pipeline sync . 2>/dev/null
activity/builds                  succeeded, changed its output
activity/commits                 succeeded, output unchanged
activity/weekly                  skipped_up_to_date
$ wc -l < activity/builds/builds.tsv
     500
```

- **A step may open network connections unless its entry says `network = "none"`.** Left out, `network` is `"any"`. With `"none"`, even `127.0.0.1` is refused. [[cite:protocol]]
- **A param whose key ends in `_env_var` passes that variable through.** The runner hands a step only a short list of its own environment variables, plus each one such a param names. So `CI_TOKEN`, if set where `sync` runs, reaches the step. [[cite:protocol]]
