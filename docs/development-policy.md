# Development policy

Use the simplest delivery path that lets you verify the change and recover
if it fails. Follow project-specific requirements and honor an explicit
request for a pull request. GitHub permissions and required checks always apply.

## Choose a delivery path

Contributors submit pull requests. A maintainer with direct-push permission
may use the first two paths below in a solo-maintained project.

| Change | Delivery | Review |
| --- | --- | --- |
| Typo, formatting or another change with no behavior impact | Direct push when permitted | Inspect the diff and check the result |
| Isolated, tested fix or small feature that is easy to reverse | Direct push when permitted | One focused local review |
| Substantial feature, cross-cutting refactor, collaboration or checks that require a PR | Pull request | Local review and independent review where useful |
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
- Check the result of any push-triggered CI. Investigate failures promptly
  and correct or revert the affected change.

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
- Run CI on pull requests and default-branch pushes where practical. Projects
  with checks already required on the candidate commit can validate before
  landing. Choose required checks per project.

Create the `coderabbit-review` label. Use the central configuration by default.
When customizing CodeRabbit, retain the organization defaults with
`inheritance: true` unless the project documents an exception.
Document project-specific delivery or testing requirements in the project.

For dependency automation, follow the [dependency policy](dependency-policy.md)
for active and dormant projects.
