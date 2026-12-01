Build the binaries from a Datalib checkout of `main`, and put them on `PATH`:

```sh
bazelisk build //datalib/backend:bin
export PATH="$PWD/bazel-bin/datalib/backend/bin:$PATH"
datalib-pipeline init ~/dl-demo/root
mkdir -p ~/dl-demo/root/system/bin ~/dl-demo/notes
```

A **data root** holds the config and everything the steps write. Each step writes exactly one folder, named by its id: [[cite:protocol]]

```diagram
{ "type": "svg", "src": "assets/layout.svg" }
```
