The other eight values of **`reason`** are about fetching, the config, or the run: [[cite:problems_rs]]

| `reason` | meaning |
|---|---|
| `fetch_failed` | the download could not fetch this record |
| `over_size_limit` | a limit in the config said not to fetch it |
| `not_found` | what was asked for is not there: a configured entry upstream lacks, or a file a record names |
| `forbidden` | a configured entry exists, and this credential cannot read it |
| `ignored` | a setting was not used, because another setting takes its place |
| `silent` | a configured entry has sent nothing new for a while |
| `noted` | nothing was lost; a finding worth publishing |
| `network_refused` | a process of a step held to no network tried to reach it |

A path in the config that is not a repository is a configured entry that is not there, so `git-commits` uses `not_found`.
