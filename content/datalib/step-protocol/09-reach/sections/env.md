Add a step whose command is `env`, export a token, and sync:

```toml
[[steps]]
id = "activity/env"
command = "env"
```

The shell that ran `sync` had 73 variables, `API_TOKEN` among them. The step received 22, sorted here:

```text
DATALIB_DAG_ATTEMPT=1
DATALIB_DAG_CHANGED_INPUTS=
DATALIB_DAG_DATA_ROOT=/Users/you/dl-demo/root
…
DATALIB_DAG_STEP=activity/env
DATALIB_PARENT_PIPE=3
DATALIB_READS={}
HOME=/Users/you
LANG=en_GB.UTF-8
LC_TERMINAL=iTerm2
LOGNAME=you
MallocLargeCache=0
PATH=/Users/you/datalib/bazel-bin/datalib/backend/bin:/Users/you/dl-demo/root/system/bin:…
PYTHONUNBUFFERED=1
RUST_LOG=info,datalib=trace,…
TMPDIR=/var/folders/…/T/
USER=you
```

`API_TOKEN` is not among them.
