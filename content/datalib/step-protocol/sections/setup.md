Build the binaries from a Datalib checkout, and put them on `PATH`. This tutorial follows `main` with the runner redesign's last steps merged (#2081, #2085, #2090, #2091):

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
