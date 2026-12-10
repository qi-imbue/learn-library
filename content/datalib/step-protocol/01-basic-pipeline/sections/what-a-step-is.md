`datalib-pipeline` runs a **DAG** (a directed acyclic graph) of steps. A **step** is any program the runner starts as a subprocess. [[cite:protocol]]

- A shell script that exits 0 is a valid step.
- Exit 0 means success. Any other exit status means failure.

Everything beyond that is the **step protocol**. It is a set of optional layers a program can adopt, each buying better incrementality, progress reporting or failure handling. [[cite:protocol]]

This chapter builds a two-step pipeline from scratch. Every later chapter starts from this pipeline and adds one feature area to it.
