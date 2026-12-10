The retry above could not succeed: the server's `Retry-After` said 3,600 seconds, and the three attempts spanned 3.2 seconds.

- **The runner's retry is for short limits and blips.** It does not read `Retry-After`. The step only names the kind, and the runner applies its fixed policy. [[cite:readme]]
- **After the last attempt the step has failed for this sync.** It does not start again for the same request unless something it reads moves. [[cite:readme]]
- **A retried failure is not counted as a failure of its own.** The attempts are one run, so the report says `3 attempts`, and `failed_before` stays 0. [[cite:readme]]

The next sync runs the step again from page 1.
