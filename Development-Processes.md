This page captures decisions we have made regarding development processes. Naturally these decisions can always be revisited but please err on the side of getting work done rather than talking about getting work done.

## Merging to 'Master'

There are a number of requirements which must be met before a change (pull request) can be merged to master.

### Code Review

Before a branch may be merged to trunk it requires to pass review by at least one reviewer. This was discussed in #17 and should be enforced by GitHub.

### Pass Packaging Tests

GitHub will automatically try to generate packages from any branch on a number of different Python versions. This includes running unit tests and potentially other tests. All of these must be successful before a branch may be merged to master.

### Collapse Merger

This was discussed in #18 and the conclusion was that we are not interested in the history of the branch. As such we require and have enforced collapsing merges to master.
