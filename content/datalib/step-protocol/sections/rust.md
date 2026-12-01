`cargo new make-report` makes the project. Replace `src/main.rs` with this, which uses only the standard library:

```rust
use std::{env, fs};

fn main() {
    let out = env::var("DATALIB_DAG_STEP").unwrap();
    let input = env::var("DATALIB_DAG_INPUTS").unwrap();
    let counts = fs::read_to_string(format!("{input}/counts.tsv")).unwrap();
    let mut rows: Vec<(u32, &str)> = counts.lines()
        .filter_map(|l| l.split_once('\t'))
        .map(|(w, n)| (n.parse().unwrap(), w))
        .collect();
    rows.sort_by(|a, b| b.cmp(a));
    let report: String = rows.iter().take(3)
        .map(|(n, w)| format!("{w}: {n}\n")).collect();
    fs::create_dir_all(&out).unwrap();
    fs::write(format!("{out}/report.txt"), &report).unwrap();
    let version = report.bytes().fold(0xcbf29ce484222325u64,
        |h, b| (h ^ b as u64).wrapping_mul(0x100000001b3));
    println!(r#"{{"event":"outcome","outputs":[{{"path":"{out}","version":"{version:x}"}}]}}"#);
}
```

The version is an FNV-1a hash of the report, so it changes exactly when the report does.

Inside the Datalib repo, a Rust step can use the `datalib_step_protocol` crate (`datalib/backend/step_protocol/`) for the variables, the verb and every line it prints. The crate has no `Cargo.toml`, so a step built with cargo outside the repo cannot depend on it, and this example sticks to the standard library.
