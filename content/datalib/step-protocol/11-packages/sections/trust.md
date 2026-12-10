**A package's programs run as the person who added it**, with everything their account can read. There is no sandbox for files. The app's review screen says so, in its warning colour, before anything is fetched. [[cite:packages]]

What protects the person is the pin:

- The bytes that run are the bytes the person reviewed, because `sha256` in `config.toml` fixes them.
- They change only when the person reviews an update and accepts it.
- A manifest swapped at the same URL is refused, not run.

Two things narrow what a package's step can do:

- A command in the manifest may say `network = "none"`. The step it writes is then held off the network like any other. [[cite:packages]]
- A step is handed only a short list of the runner's environment variables, so another tool's token does not reach it. [[cite:protocol]]

The probe is not held off the network, whatever the manifest says for the ingest. It gets the environment a step gets, less what only the runner sets. [[cite:protocol]] [[cite:httpprobe]]
