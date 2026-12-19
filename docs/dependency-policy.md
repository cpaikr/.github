# Dependency updates

## Choose coverage

Keep GitHub Dependabot alerts and security fixes enabled on code repositories,
including dormant projects. Review participation every three months. Include
public and approved private projects with supported dependencies and development
on the default branch in the last three months. Ignore bot churn and policy-only
commits. Skip archived, configuration-only and dormant projects for routine updates.

Use the free hosted [Mend Renovate app](https://github.com/apps/renovate) with
**Only select repositories**. Check private project restrictions before granting
access. Keep the private inventory in GitHub installation settings.

For a new eligible project, enable issues, verify security updates and add
read-only PR checks. Commit a root `renovate.json` like this example for day 8.

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>cpaikr/.github//renovate/default"],
  "schedule": ["* * 8 * *"]
}
```

Choose the least populated monthly window. Omit the schedule for day 1.
Select the project in the app and confirm the Dependency Dashboard detects
the expected manifests. When retiring a project, remove app access and resolve
outstanding routine PRs while keeping security coverage.

## Security fixes

Triage alerts promptly, including alerts without an automated fix. If a fix needs
manual work, open a focused PR without waiting for the monthly window or release
age. Check whether an existing PR already includes the fix.

Dependabot owns security PRs. Leave routine Dependabot version updates off.
Where a Dependabot configuration is needed, set the version PR limit to zero.
The [Renovate preset](../renovate/default.json) disables both GitHub alert and
OSV vulnerability PRs. Never disable alerts or security fixes during migration.

## Routine updates

Change shared rules in the preset and keep only scheduling and project exceptions
in consumers. Changes on the default branch reach every consumer on its next run.

- Spread projects across days 1, 8, 15 and 22 of each month (Asia/Seoul).
  Renovate proposes releases at least seven days old. Investigate pending
  updates when a release timestamp is missing.
- Group patches and minors by ecosystem for Cargo, npm (including pnpm),
  GitHub Actions, Go modules, Python and NuGet. Include action digest refreshes
  in the Actions group. Allow one concurrent Renovate PR per repository.
- Approve major upgrades individually in the Dependency Dashboard before
  Renovate opens a PR. The same rule applies to breaking Cargo updates,
  including incompatible 0.x releases. Check the migration plan first.
  Dashboard approval never authorizes merging. Keep automerge off.

## Monthly review

Check for failed scans, stale dashboards, pending approvals and overlapping
security fixes. Confirm that the expected tests actually ran on each bot PR.
Keep test jobs read-only, without release credentials or privileged triggers.
Leave owner-only status publication to the maintainer after reviewing the
exact head. Investigate skipped checks before merging. Preserve branch rules.

Inspect lockfile changes, pinned action revisions and release impact. Follow
the [development policy](development-policy.md) for review. Request CodeRabbit
once for high risk or an explicit request. Leave routine updates unlabeled.
