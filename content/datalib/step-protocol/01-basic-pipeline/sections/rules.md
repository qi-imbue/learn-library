The runner's correctness rests on three rules: [[cite:protocol]]

1. **Write only under your own tree.** The loader refuses a config in which two step ids are equal or one is nested inside another.
2. **Be idempotent.** A retry or a re-run starts the program again, and must be safe.
3. **A commit is a correct state.** A step never leaves a half-written tree, on any path: success, failure, interrupt or crash.

`git-commits` follows rule 3 by writing `commits.tsv.new` and then renaming it over `commits.tsv`. A rename within one folder replaces the file in one operation. A crash during `git log` leaves the old `commits.tsv` whole.
