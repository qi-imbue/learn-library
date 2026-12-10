A step that reads a web service fails in ways a step that reads a local file does not:

- the service is down, or the network drops for a second;
- the service refuses more requests for a while, because you sent too many;
- the service refuses your credentials, and only a person can fix them.

A retry fixes the first two. It cannot fix the third, and retrying a bad credential only wastes requests.

The runner cannot tell these apart from an exit status. This chapter shows how a step **classifies** its failure, so that the runner retries what a retry can fix and fails fast on the rest. [[cite:protocol]]
