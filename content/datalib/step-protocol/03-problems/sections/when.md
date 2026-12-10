When each part happens:

- **While the step runs**, the runner writes each `problem` line's row at most a second after the line. A person can see it before the step ends. [[cite:protocol]]
- **When the step ends**, the runner deletes the rows that the step's `covered` lines covered and that the run did not find again. [[cite:protocol]]
- **At rest**, the Manage counts read each step's stores. A plain `.sqlite` file such as `problems.sqlite` is counted even while its step runs. [[cite:mutes]]
- **After the next `unified_grid_and_search_index` run**, the problems grid and the banners show the rows. [[cite:protocol]]

A person who has seen a problem and cannot fix it can **mute** it in the problems grid. A muted row stays, and counts toward nothing. The mute is kept by the row's `problem_uuid`, so it holds across syncs while the same problem is found again. [[cite:mutes]]

A step run by hand, outside the runner, prints its `problem` and `covered` lines and nothing keeps them. [[cite:protocol]]
