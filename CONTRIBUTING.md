# Contributing to cpaikr

Open a pull request in the project you want to change. Follow its contribution
guide and testing instructions where available. If a change affects a public
interface or requires a migration, describe the proposed behavior and who
it affects before investing in a large implementation.

## Prepare the change

1. Start from the project's intended base branch. Keep unrelated changes out
   of the pull request.
2. For a bug, reproduce it and add a regression test when practical. Use
   synthetic examples. Keep credentials, client documents and identifying
   data out of code, logs, screenshots and discussions.
3. Run the project's required checks and the tests that exercise your change.
   Update examples or documentation when users need to do something differently.

## Open the pull request

Explain the problem, what changes for users and how you verified the result.
Mention skipped checks and any compatibility or migration concerns. Use a
draft if the work is still in progress.

For a calculation change, include a small example with the expected result.
For a data migration, describe how to detect a partial failure and recover.
These details help maintainers choose the right
[review and validation steps](https://github.com/cpaikr/.github/blob/main/docs/development-policy.md).

Respond to actionable feedback and explain any suggestion you decide against.
Maintainers handle review requests and merging.
