The loop runs nothing on a timer. It wakes when someone **announces** a change: whoever commits to `system/supervisor.sqlite` then writes one line, saying what changed, to every FIFO in `system/supervisor-listeners/`. [[cite:readme]] [[cite:announce]]

```diagram
{ "type": "svg", "src": "assets/wake.svg" }
```

A **FIFO** (a named pipe) is a file that one process writes and another reads, with nothing stored on disk. Each process that waits on the loop makes one, named `<pid>-<n>.fifo`. [[cite:readme]]
