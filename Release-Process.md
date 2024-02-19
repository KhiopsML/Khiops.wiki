_In progress_
# Release Checklist Template

_You may copy this release checklist in a release issue add ad-hoc tasks for a specific release._
```md
- [ ] Check that all CI tests pass on the `dev` branch
- [ ] Create a pre-release tag (beta or release candidate, see [Versioning][versioning]) in the `dev` branch
  - Build the [Ubuntu/Debian][pack-debian] and [Rocky Linux][pack-rpm] packages
  - Build the executable for [Windows][pack-nsis]
- [ ] Execute the end-to-end tests (aka. LearningTest) in all supported environments
  - If there are major issues, fix them and go back to "Create a pre-release tag..."
- [ ] Update the [pdf documentation][pdf-docs]
- [ ] Update the technical repo [khiops-win-install-assets][win-install-assets]
  - Update the versions of all assets that require an update
- [ ] Merge `dev` into `main` (via PR)
- [ ] Tag main with the version (ex. `v10.2.1`, see [Versioning][versioning] )
- [ ] Create branch `v10.2.1-hotfix` branched from the tagged commit in `main`
- [ ] Rebase `dev` onto main
  - Locally execute `git fetch`, then `git switch main`, `git switch dev` and `git rebase dev`
  - In 

[pack-debian]: https://github.com/KhiopsML/khiops/actions/workflows/pack-debian.yml
[pack-rpm]: https://github.com/KhiopsML/khiops/actions/workflows/pack-rpm.yml
[pack-nsis]: https://github.com/KhiopsML/khiops/actions/workflows/pack-nsis.yml
[win-install-assets]: https://github.com/khiopsml/khiops-windows-install-assets
[pdf-docs]: https://github.com/khiopsml/khiops-pdf-docs
[versioning]: https://github.com/KhiopsML/khiops/wiki/Release-Process#versioning
```

# Versioning
The versioning scheme for Khiops has the following format `MAJOR.MINOR.PATCH{-PRE_RELEASE}` where
- `MAJOR` is a number and marks a major release. It contains major and minor features, API changes (probably) and bug fixes.
- `MINOR` is a number and marks a minor release. It contains minor features and bug fixes.
- `PATCH` is a number and marks a patch release. It contains only bug fixes.
- `PRE_RELEASE` is one of `a`, `b`, `rc` followed by a number and marks a pre-release status:
  - `a` is an Alpha release : A limited release for initial private testing.
  - `b` is a Beta release : A wider release for public testing.
  - `rc` is a Release Candidate : a candidate for a release. If we find no major bugs it may become a definitive release.

# Tags
You must prefix tag for a version with a `v` (ex. `v10.2.1-b1`). Tags for releases are only on the `main` branch. Tags for pre-release may go in `dev` and ocasionally in a feature branch.