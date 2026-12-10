A pipeline that runs for months meets four situations that an ordinary run does not cover:

1. **You mistype a param.** The step should refuse it before anything runs, not halfway through a sync.
2. **You want a step to start over** from nothing.
3. **You upgrade a step's program**, and what it wrote is in the old program's format.
4. **A step's files hold disk they no longer need.**

For each of these, the runner can start the step's program with one **verb** appended to its command: `--check`, `--reset`, `--prepare`, `--collect` or `--compact`. [[cite:protocol]]

This chapter starts from chapter 1's pipeline and teaches its two programs each verb in turn.
