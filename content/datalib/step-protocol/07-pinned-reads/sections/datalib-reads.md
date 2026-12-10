Run 1 in the `pinned` experiment logged these two lines:

```text
DATALIB_READS = {"markdown/ingest":"8bd5f8ad…4c9dc3:032f87d7d4ed4ea91725a2733f2f94338c34745c"}
read 3000 notes at 02d7a0d1
```

- `DATALIB_READS` is a JSON object. It maps each input's path to the version the runner started this run against, as `<fingerprint>:<version>`. [[cite:protocol]]
- The fingerprint is a hash of the producing step's definition. A raw store's version is a commit: the last one at which its content moved. [[cite:protocol]]
- So the commit is everything after the first `:`. Here run 1 was started against commit `032f87d7`. [[cite:protocol]]
- It then opened `main` and read commit `02d7a0d1`, which the second download sealed while run 1 slept. This is the read that `pinned` forbids.

The runner sets `DATALIB_READS` in `files` mode too, as the `files` run's log showed.
