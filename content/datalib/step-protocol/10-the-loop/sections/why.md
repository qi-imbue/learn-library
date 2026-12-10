Chapter 1 ran `datalib-pipeline sync` by hand for every sync. Each such `sync` is a whole runner of its own:

1. it takes a lock on the data root;
2. it runs its start-up work;
3. it runs the steps;
4. it exits once nothing is left to do. [[cite:readme]]

Now suppose you sync from several places: by hand, from an hourly script, and from the desktop app. You want one process to run all of them, and any terminal to see what that process is doing.

That process is **`datalib-pipeline serve`**. It runs until stopped, and serves every sync, stop, reset and config edit written for its data root. The desktop app keeps one running for each library it has open. [[cite:readme]] [[cite:cli]]
