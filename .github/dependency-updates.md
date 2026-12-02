---
release: release-please
---
# Dependency updates

Rules for merging Renovate pull requests in this repo, by hand or with an agent such as the Kehrwoche
(Miragon/github-governance, `kehrwoche/`).

- The action runs from the checked-in `dist/`. An update in `package.json` has no effect until `dist/` is rebuilt. On
  Renovate branches the workflow `dist` rebuilds it and pushes the commit `chore: rebuild dist`. If `dist` is red, the
  build failed: do not merge, a human looks.
- The workflow `check` runs `yarn dist` (lint, type check, bundle) and fails if `dist/` is not the build of the
  commit.
- The workflow `e2e` runs the action of the pull request against Google Cloud: a build that pushes an image, and a
  build that must fail the action. It catches errors that only show at run time, such as #49. On Renovate branches,
  the run after `chore: rebuild dist` tests the update.
- Merge when `check` and `e2e` are green.
- A merged update reaches users only with a new release: the workflows that use the action pin a tag such as
  `v2.1.1`. Renovate writes npm updates as `fix(deps)`, so release-please opens a release pull request with the next
  patch version. Merge it when `check` and `e2e` are green: that creates the tag and the GitHub release. The header
  lets the Kehrwoche merge it.
