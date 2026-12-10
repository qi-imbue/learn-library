Every config has two locks without declaring them. Each has 4 **slots**: at most 4 steps hold it at once. [[cite:locks]]

| lock | held by a step that names no lock and |
|---|---|
| `network` | declares no `inputs` |
| `cpu` | declares `inputs` |

- A step with no inputs reads something outside the graph, in practice a download. A step with inputs computes from what other steps wrote. [[cite:configlocks]]
- Downloads and computations draw on separate budgets. A download waiting out a rate limit keeps no computation from starting. [[cite:readme]]
- A step holds its locks from the moment the runner starts its process until the process exits. A step whose lock has no free slot waits. [[cite:tick]]

In this pipeline:

- `network`: `activity/commits`, `tracker/tickets`, `tracker/pages`;
- `cpu`: `activity/weekly`, `activity/authors`, `activity/hours`.
