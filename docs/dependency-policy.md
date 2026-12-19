# Dependency updates

The public pilot covers `pptdif`, `xldif` and `krx-cli`. Use the free hosted
[Mend Renovate app](https://github.com/apps/renovate) with access limited to
those three repositories. Adding projects or granting private access needs
a separate decision.

## Security fixes

Keep GitHub Dependabot alerts and security updates enabled. Triage alerts
promptly, including alerts without an automated fix. If a fix needs manual
work, open a focused PR without waiting for the monthly window or release
age. Check whether an existing PR already includes the fix.

Dependabot owns security PRs. Leave routine Dependabot version updates off.
The [Renovate preset](../renovate/default.json) disables both GitHub alert
and OSV vulnerability PRs. Verify security settings before migrating a project
and keep them enabled if Renovate is paused or removed.

## Routine updates

Each pilot's `renovate.json` extends `github>cpaikr/.github//renovate/default`.
Change shared rules here and keep only project exceptions in the consumer.
Changes on the default branch reach every consumer on its next run.

- On the first day of each month (Asia/Seoul), Renovate can propose releases
  at least seven days old. Check the Dependency Dashboard for pending updates
  when a release timestamp is missing.
- Group minor and patch updates separately for Cargo, npm (including pnpm)
  and GitHub Actions. Include action digest refreshes in the Actions group.
  Allow at most two concurrent Renovate PRs per repository.
- Approve major upgrades individually in the Dependency Dashboard before
  Renovate opens a PR. The same rule applies to breaking Cargo updates,
  including incompatible 0.x releases. Check the migration plan first.
  Dashboard approval never authorizes merging. Keep automerge off.

## Review and verification

Confirm the app can load the preset and create a Dependency Dashboard issue
in each project. Check that the first bot PR runs the expected tests. Keep
PR jobs read-only, with no release credentials or privileged triggers.
Investigate skipped checks before merging. Preserve existing branch rules.

Inspect lockfile changes, pinned action revisions and release impact. Follow
the [development policy](development-policy.md) for review. Request CodeRabbit
once for high risk or an explicit request. Leave routine updates unlabeled.
