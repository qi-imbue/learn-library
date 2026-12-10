Datalib's repository has a script that packs the folder: [[cite:packages]]

```text
$ scripts/pack_datalib_package.py ~/src/datalib-git-activity ~/src/datalib-git-activity/out
/Users/you/src/datalib-git-activity/out/datalib-package.toml
$ ls ~/src/datalib-git-activity/out
datalib-package.toml
git-activity-0.1.0-any.tar.gz
```

It writes one archive per folder under `build/`, and copies the manifest with an `[artifacts]` table added:

```toml
[artifacts]
any = { url = "git-activity-0.1.0-any.tar.gz", sha256 = "9ead5b1bea7e57e719750013b2644dd8df6eeb15aee06ed3ff4a54be7919096a", size = 1112 }
```

- The archive's `url` is relative to the manifest, so the two files are published side by side. [[cite:packages]]
- The script needs Python 3.11 or newer. [[cite:packages]]
- Packing the same files twice gives a different archive, and so a different hash: the gzip header records the time of packing. Pack once per version.
