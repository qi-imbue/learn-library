A stop reaches the step as two signals: [[cite:readme]]

1. **SIGINT**, at once, to the step's whole **process group**: the step's process and every process it started that stayed in its group.
2. **SIGKILL**, to the same group, 15 seconds later, if anything in it is still running. [[cite:readme]]

The runner starts each step as the leader of a process group of its own, which is what lets one signal reach the step and its children together. [[cite:protocol]]

```diagram
{ "type": "svg", "src": "assets/stop-timeline.svg" }
```

The lower lane is a step that ignores SIGINT (`sh -c 'trap "" INT; sleep 600'`). The runner killed it 15.00 seconds after the stop, and recorded it as ended by signal 9.
