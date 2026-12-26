# Verify the tagged commit before publishing

The release calls the project's own full CI workflow. GitHub loads both
workflows from the same revision. Both runners check out the commit from the
tag push, even if `main` advances while they run.

## Full CI

Add `workflow_call` alongside the existing triggers in
`.github/workflows/ci.yml`. Use the project's setup steps and full test
command in place of the Python example. A release must run every supported
platform, including those skipped by a faster pull request check.

```yaml
name: Full checks
on:
  workflow_call:
  workflow_dispatch:
permissions:
  contents: read
jobs:
  check:
    strategy:
      fail-fast: false
      matrix:
        os: [blacksmith-2vcpu-ubuntu-2404, blacksmith-2vcpu-windows-2025]
    runs-on: ${{ matrix.os }}
    timeout-minutes: 30
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
        with:
          ref: ${{ github.sha }}
          persist-credentials: false
      - run: python scripts/check.py
```

If CI cancels superseded runs, put each release in its own concurrency group
using `github.run_id`. A branch push must never cancel a release check.

## Release

In `.github/workflows/release.yml`, make publication depend on the entire
called workflow. This example only reports eligibility. Replace the actor
with the project's maintainer and retain its version and main-branch checks.

```yaml
name: Release
on:
  push:
    tags: ['v*']
permissions:
  contents: read
jobs:
  verify:
    if: github.actor == 'sjunepark'
    uses: ./.github/workflows/ci.yml
  publish:
    needs: verify
    runs-on: blacksmith-2vcpu-ubuntu-2404
    timeout-minutes: 10
    steps:
      - name: Confirm the tag still points to the tested commit
        shell: bash
        env:
          GH_TOKEN: ${{ github.token }}
        run: |
          # Resolve only refs/tags, even when a branch shares this name.
          # A lightweight tag already points at a commit. Peel annotated tags.
          object=$(gh api "repos/$GITHUB_REPOSITORY/git/ref/tags/$GITHUB_REF_NAME" --jq '.object | .type + " " + .sha')
          while [[ "$object" =~ ^tag[[:space:]]([0-9a-f]{40})$ ]]; do
            object=$(gh api "repos/$GITHUB_REPOSITORY/git/tags/${BASH_REMATCH[1]}" --jq '.object | .type + " " + .sha')
          done
          if [[ "$object" != "commit $GITHUB_SHA" ]]; then
            echo "::error::The tag no longer identifies the tested commit"; exit 1
          fi
          echo "Eligible to publish $GITHUB_SHA"
```

For a separate archive job, check out `github.sha` there too, use
`needs: [verify, build]` on `publish` and download the artifact from this run.
Grant write permission only to the job that publishes. Keep the default
success condition so a failed, skipped or cancelled prerequisite blocks it.
Keep release tags immutable. This last check catches a moved tag before
publication starts. Only tag protection can prevent a later rewrite.

See [xldif CI](https://github.com/cpaikr/xldif/blob/260fc2629bdb97a5927590d3510cc827e16abf94/.github/workflows/ci.yml)
and its [release jobs](https://github.com/cpaikr/xldif/blob/260fc2629bdb97a5927590d3510cc827e16abf94/.github/workflows/release.yml)
for a Windows archive built alongside the Linux and Windows checks.
