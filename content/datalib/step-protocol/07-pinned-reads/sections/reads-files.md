The `notes/backlinks` entry sets no `reads`, so it has the default, `reads = "files"`. [[cite:protocol]]

- **What it guarantees:** no producer of the step's inputs runs while the step does, in either order. [[cite:protocol]]
- So the step may read its inputs as they are on disk. Opening the store's latest state is correct in this mode, because nothing moves it during the run.
- The runner enforces this with a read/write lock on each step's tree. The producer holds `write` while it runs. A `files` reader holds `read`. [[cite:readme]]
- It is the safe choice for a program that knows nothing about versions. [[cite:protocol]]

The cost is on the producer's side, and the next level measures it.
