Build the binaries from a Datalib checkout, and put them on `PATH`:

```sh
bazelisk build //datalib/backend:bin
export PATH="$PWD/bazel-bin/datalib/backend/bin:$PATH"
datalib-pipeline init ~/dl-demo/root
mkdir -p ~/dl-demo/root/system/bin
```

A **data root** holds the config and everything the steps write. `init` writes a `config.toml` with no steps in it. [[cite:cli]]

Each step writes exactly one folder under the data root, named by the step's id. [[cite:protocol]]

```diagram
{ "type": "svg", "src": "assets/layout.svg" }
```
