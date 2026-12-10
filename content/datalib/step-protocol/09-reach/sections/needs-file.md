A step held to `network = "none"` can still read a file from **Hugging Face**, a site that hosts model files in git repositories. Its program names the file from `--prepare`, and the runner downloads it. [[cite:protocol]]

`system/bin/model-card` names a 449-byte file and prints its start:

```sh
#!/bin/sh
set -e
repo=ggml-org/embeddinggemma-2-GGUF
rev=6ea3e3a309d12a4779cfda98b8c19800d2d5da71
sha=319bbb434d2abe8f54f8571fa1e90973aa3cde85ab260312b7b7f8e3d9da02f5
if [ "$1" = --prepare ]; then
  printf '{"event":"needs_file","step":"%s","from":"huggingface",' "$DATALIB_DAG_STEP"
  printf '"repo":"%s","revision":"%s",' "$repo" "$rev"
  printf '"file":"README.md","sha256":"%s"}\n' "$sha"
  exit 0
fi
head -c 40 "$DATALIB_MODELS_DIR/$repo/$rev/README.md"
```

```toml
[[steps]]
id = "activity/model-card"
command = "model-card"
network = "none"

[[programs]]
command = "model-card"
verbs = ["prepare"]
```

The `[[programs]]` entry is what makes the runner send `--prepare` to this program. [[cite:protocol]]
