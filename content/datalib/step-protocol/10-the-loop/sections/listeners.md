With `serve` running in terminal 1:

```text
$ ls -l system/supervisor-listeners
prw-------@ 1 you  staff  0 10 Dec 14:51 85838-0.fifo
prw-------@ 1 you  staff  0 10 Dec 14:51 85838-1.fifo
```

- The `p` in `prw-------` marks a FIFO.
- Both belong to `serve`, pid 85838. A following `sync`, the app's server and the app's live view each make one too. [[cite:readme]]
- An announcer opens each FIFO without blocking. When no process holds one open, its owner is gone, and the announcer deletes it. [[cite:announce]]
- A waiting process makes its FIFO **before** it reads the state it waits on. A line announced between the read and the wait stays in the pipe, so it is not missed. [[cite:readme]]
