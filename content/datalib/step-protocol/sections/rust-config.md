Build it, copy it in, and append its step:

```sh
cargo build --release
cp target/release/make-report ~/dl-demo/root/system/bin/
```

```toml
[[steps]]
id = "notes/report"
command = "make-report"
inputs = ["notes/count"]
```

A sync then prints:

```text
notes/copy      succeeded, output unchanged
notes/count     skipped_up_to_date
notes/report    succeeded, changed its output
```

`notes/report` ran because it had never succeeded. `report.txt` holds the three most frequent words. [[cite:readme]]
