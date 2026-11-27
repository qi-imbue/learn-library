`datalib-pipeline` runs a **DAG** of steps. A **step** is any program the runner starts as a subprocess. [[cite:protocol]]

- A shell script that exits 0 is a valid step.
- Exit 0 means success. Anything else means failure.

Everything beyond that is the **step protocol**: optional layers a program can adopt for incrementality, progress and failure handling. [[cite:protocol]]

This tutorial builds one pipeline from three custom programs, in shell, Python and Rust. Then it adds a source from `datalib-step`, the step program Datalib ships, which the runner treats like any other.
