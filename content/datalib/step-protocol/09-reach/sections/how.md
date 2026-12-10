The runner holds a step differently on each platform: [[cite:configmodel]] [[cite:sandbox]]

- **macOS**: the command runs under `/usr/bin/sandbox-exec`, with a profile that refuses every socket but a unix one. It also refuses the system's name resolver, so a host name does not resolve.
- **Linux**: a **seccomp** filter, a list of system calls the kernel refuses for one process, is installed in the child just before it runs the program. It refuses creating any socket but a unix one, and `io_uring_setup`, since an io_uring can create a socket without the `socket` call.

On both:

- Every process the step starts inherits the hold, and cannot remove it. Neither way needs a privilege.
- Unix sockets, pipes and files still work. `localhost` is refused like any other address.
- The step's `--prepare`, `--check` and other verb runs are held the same way.
- `DATALIB_STEP_SANDBOX=off`, in the runner's environment, turns every hold off. It exists for a kernel that refuses the hold, such as gVisor, which Modal's sandboxes run on.
