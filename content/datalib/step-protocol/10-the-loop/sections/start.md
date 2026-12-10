Start from chapter 1's pipeline in `~/dl-demo/root`:

- `activity/commits` runs `git-commits`, which writes `commits.tsv` and reports `HEAD` as its version;
- `activity/weekly` runs `weekly-activity`, which counts commits per ISO week into `weekly.tsv`.

The programs and the config stay as chapter 1 left them until the last two levels. What changes is how they are run.

Open two terminals. In each, put the binaries on `PATH` and work from the data root:

```sh
export PATH="$HOME/src/datalib/bazel-bin/datalib/backend/bin:$PATH"
cd ~/dl-demo/root
```

The runner keeps its record in plain SQLite files, so the `sqlite3` shell that ships with macOS reads them. [[cite:readme]]
