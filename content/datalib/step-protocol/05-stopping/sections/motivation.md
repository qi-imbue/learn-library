Some steps take minutes. A person who started a sync may want it to end before the step does: to free the machine, to change the config, or because they synced the wrong thing.

They press **Stop** in the app, run `datalib-pipeline stop`, or press Ctrl-C on `sync`. What they want is:

1. the step ends soon;
2. what it already finished is kept;
3. the next sync carries on from there, rather than from the start.

The runner can only ask the step to stop. Items 2 and 3 depend on how the step answers. This chapter builds a step that answers well. [[cite:protocol]]
