Sync `activity/model-card` (a step held to `network = "none"` whose `--prepare` names a Hugging Face file) with an empty models folder. Abridged stderr, each event trimmed to the keys that matter:

```json
{"event":"invocation_start","verb":"prepare",…}
{"event":"log","msg":"needs README.md from ggml-org/embeddinggemma-2-GGUF at 6ea3e3a3…"}
{"event":"invocation_start",…}
{"event":"progress_message","msg":"downloading README.md from ggml-org/embeddinggemma-2-GGUF at …"}
{"event":"log","stream":"stdout","msg":"license: apache-2.0"}
```

- The runner downloads `https://huggingface.co/<repo>/resolve/<revision>/<file>`. It puts it at `<models folder>/<repo>/<revision>/<file>`. [[cite:protocol]]
- The models folder is `$DATALIB_MODELS_DIR`, else `~/.cache/datalib/models`. The step is handed the same variables, so it finds the file. [[cite:protocol]]
- Before every run the runner checks the file's sha256, and downloads it again if it is missing or wrong. [[cite:protocol]]
- `revision` must be a commit hash, 40 hex digits. [[cite:protocol]]
- `step` is required on this line as on every event. Without it the runner logs ``a needs_file line that does not read (missing field `step`)`` and downloads nothing. [[cite:protocol]]
