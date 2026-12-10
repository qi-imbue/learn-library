Start from chapter 1's pipeline: `activity/commits` writes `commits.tsv`, and `activity/weekly` counts it per week.

This chapter adds four steps:

| step | reads | does |
|---|---|---|
| `tracker/tickets` | the tracker's API | fetches the tickets export |
| `tracker/pages` | the tracker's API | fetches the wiki pages export |
| `activity/authors` | `activity/commits` | counts commits per author |
| `activity/hours` | `activity/commits` | counts commits per hour of the day |

A fifth, `activity/churn`, comes later, with `exclusive`.

The tracker steps are stand-ins: they sleep for 2 seconds where a real program would make its request. The new counting programs sleep for 2 seconds too. The sleeps do no work. They are there only so that the timestamps in this chapter show which steps ran at the same time.
