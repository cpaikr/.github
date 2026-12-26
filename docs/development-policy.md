# Development policy

Use the simplest delivery path that lets you verify the change and recover
if it fails. Follow project-specific requirements and honor an explicit
request for a pull request. GitHub permissions and required checks always apply.

## Choose a delivery path

Develop on `main` and keep it releasable. A version tag marks production, so
work on `main` is unreleased until it is tagged. Use short-lived branches for
pull requests or unfinished work, and do not keep a permanent `dev` branch.

Contributors submit pull requests. In a solo-maintained project, a maintainer
with direct-push permission uses the direct-push paths below by default.

| Change | Delivery | Review |
| --- | --- | --- |
| Typo, formatting or another change with no behavior impact | Direct push when permitted | Inspect the diff and check the result |
| Isolated, tested fix or small feature that is easy to reverse | Direct push when permitted | One focused local review |
| Substantial feature or cross-cutting refactor that is tested and easy to reverse | Direct push when permitted, in reviewable commits | Local review and independent review where useful |
| Collaboration, or checks that must pass before landing | Pull request | Local review and independent review where useful |
| High risk or difficult recovery | Pull request | Focused independent review and one CodeRabbit review |

Judge risk by what could go wrong and how quickly you could detect and undo
it. A one-line rounding change can silently misstate a valuation. Treat changes
that could compromise security, financial accuracy, data integrity, public
compatibility, release artifacts or shared infrastructure as high risk.
When verification is difficult, get an independent review.

## Verify and deliver

- Run the checks relevant to the change and any checks the project requires.
  Before a direct push, fetch the destination, inspect all outgoing commits
  and push only a fast-forward update. If required checks cannot run on the
  candidate commit before the push, use a pull request.
- For pull requests, explain the outcome and validation. Resolve actionable
  feedback, check the final diff and confirm required checks and approvals
  on the intended head. Preserve individual commits when the project allows.
- Continue working while push-triggered CI runs, then check its result.
  Correct or revert a failing change before pushing unrelated work or tagging.

## Release from a tag

- Tag a commit that is already on `main`. Only the maintainer pushes release
  tags or starts a release.
- Run the full test suite on every
  [supported platform](#choose-platforms-and-runners) against the exact commit
  being released, and publish only if it passes. Run it in the release workflow
  or have that workflow confirm a successful full run for the same commit.
  A build or version check alone is insufficient. The
  [reusable workflow example](release-checks.md) shows a release that
  waits for both platforms on the tagged commit.
- Never move or reuse a published tag. Fix a bad release with a new version.
- If a project deploys automatically from `main`, a push is a production
  release. Deploy from a tag or a manual run instead. Where the host cannot
  do that, document a separate production branch in the project and move it
  only by fast-forward.

## Request reviews selectively

Omit `coderabbit-review` on routine pull requests. For high risk or an explicit
request, a maintainer applies the label once the pull request is ready.
A pull request opened solely to run CI needs no external review by default.
Assess each pull request in a stack separately.

Check for an existing request or review before triggering one. A label or
skipped check does not establish review coverage. If review is required,
confirm it covered the material risk before merging. If coverage is missing,
resolve the gap with the maintainer. Routine follow-up pushes do not need
another request. Handle feedback that arrives automatically.

See the [organization review settings](https://github.com/cpaikr/coderabbit)
for trigger details.

## Configure a project

Use the default branch for the protections below unless the project has a
different integration branch. Apply these rules where GitHub supports them.

- Require a pull request except for the designated solo maintainer. Set the
  default required approval count to zero and require resolved conversations.
- Block force pushes and branch deletion. Keep other protections in effect
  for administrators and preserve project-specific required checks.
- Keep CI on pull requests and `main` pushes to one fast job, on Windows where
  Windows behavior is critical and on Linux otherwise. Add the other platform
  only when the change affects it.
- Cancel superseded runs on the same branch, but never a release run. Skip
  documentation-only changes, except where a required check would then stay
  pending or the documentation is itself tested.
- Leave the full platform matrix to releases and manual runs. Until a project's
  release enforces the full suite, keep its existing CI coverage.
- Choose required checks per project. Projects with checks already required on
  the candidate commit can validate before landing.

Create the `coderabbit-review` label. Use the central configuration by default.
When customizing CodeRabbit, retain the organization defaults with
`inheritance: true` unless the project documents an exception.
Document project-specific delivery or testing requirements in the project.

For dependency automation, follow the [dependency policy](dependency-policy.md)
for active and dormant projects.

## Choose platforms and runners

Support and test Linux and Windows by default. Windows matters most because
most users work there. Do not run CI on macOS. Passing on Linux is usually
enough evidence for it. Where code has macOS-specific branches, compile-check
that target from Linux when practical.

Remove existing macOS jobs. For each check that ran only there, move it to
Linux or Windows, document it as a local check on a Mac, or record why it is no
longer needed. A release may still build its macOS binary on a macOS runner.

Public and private repositories use the same Blacksmith runners:

| Linux | Windows |
| --- | --- |
| `blacksmith-2vcpu-ubuntu-2404` | `blacksmith-2vcpu-windows-2025` |

These are the default sizes. Blacksmith bills beyond its monthly allowance, so
use a larger runner only when a slow job justifies the cost.

Keep a job on a GitHub-hosted runner only when one of these applies, and note
the reason in the workflow:

- It publishes to npm with trusted publishing, which npm accepts only from
  GitHub-hosted runners.
- It runs in a container. Blacksmith exposed runner credentials while starting
  one in [kasb](https://github.com/cpaikr/kasb/blob/main/docs/release.md).
- It builds a release on Ubuntu 22.04 to support an older glibc. Blacksmith has
  deprecated that image.
- It fails only because of Blacksmith's Windows runner, which is in public beta.
