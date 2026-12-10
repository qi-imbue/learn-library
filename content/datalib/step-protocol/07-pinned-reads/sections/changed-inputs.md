`DATALIB_DAG_CHANGED_INPUTS` names, one per line, the inputs whose version moved since the step's last success. [[cite:protocol]] Have `backlinks` print it, after the `commit = …` line:

```python
print("changed inputs:", repr(os.environ["DATALIB_DAG_CHANGED_INPUTS"]), flush=True)
```

What it printed over four syncs, run with the program of the next three levels:

| before the sync | the step | `DATALIB_DAG_CHANGED_INPUTS` |
|---|---|---|
| `env` removed from `notes/backlinks` | ran | `'markdown/ingest'` |
| one note edited | ran | `'markdown/ingest'` |
| nothing changed | `skipped_up_to_date` | |
| `code_version = "2"` added to `notes/backlinks` | ran | `'markdown/ingest'` |

- On a first run, or when the step's own definition changed, it names every input. [[cite:protocol]]
- So a step with one input sees that input named on every run. The variable tells such a step that a run is due. It does not say what moved inside the input.
