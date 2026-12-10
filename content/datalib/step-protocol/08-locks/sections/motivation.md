Two situations come up as the pipeline from chapter 1 grows.

**Two steps share one remote service.** Say your team's tracker exports tickets and wiki pages through an API that serves one request per account at a time. A second request made while the first is open is refused. Two steps that each fetch one export will collide whenever they run at once.

**Several CPU-heavy steps compete** for the same cores and memory. One of them may need the machine to itself.

The config's graph shows neither. Two steps that share no input look independent to the runner, and it runs them side by side. **Locks** are how a config says what the graph does not. [[cite:readme]]
