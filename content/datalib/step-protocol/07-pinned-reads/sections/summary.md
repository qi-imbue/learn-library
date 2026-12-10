What decides when a consumer starts, and what it may read:

| setting | who sets it | what it does |
|---|---|---|
| `reads = "files"` (default) | the consumer's config | no producer of its inputs runs while it does; read the files on disk |
| `reads = "pinned"` | the consumer's config | producers keep writing; read only the commit in `DATALIB_READS` |
| `streams_output` and `checkpoint` | the producer's program | a `pinned` consumer may start on each seal |
| `start = "after_inputs_settle"` | the consumer's config | run once, when nothing upstream is running or about to run |

Two things tell a consumer what to read:

- `DATALIB_DAG_CHANGED_INPUTS` names which inputs moved, or every input on a first run or a changed definition. [[cite:protocol]]
- The store's `dolt_diff_<table>` says which rows moved between the commit read last and the one in `DATALIB_READS`. [[cite:doltlite]]
