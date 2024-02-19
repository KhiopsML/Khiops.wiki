# Versioning
The versioning scheme for Khiops has the following format `MAJOR.MINOR.PATCH{-PRE_RELEASE}` where
- `MAJOR` is a number and marks a major release. It contains major and minor features, API changes (probably) and bug fixes.
- `MINOR` is a number and marks a minor release. It contains minor features and bug fixes.
- `PATCH` is a number and marks a patch release. It contains only bug fixes.
- `PRE_RELEASE` is one of `a`, `b`, `rc` followed by a number and marks a pre-release status:
  - `a` is an Alpha release : A limited release for initial private testing.
  - `b` is a Beta release : A wider release for public testing.
  - `rc` is a Release Candidate : a candidate for a release. Only major bug are fixed before making a definitive release

# Release Checklist Template

_You may copy this release checklist in a release issue add ad-hoc tasks for a specific release._
```md
- [ ] Check that all CI tests pass on the `dev` branch
- [ ] Execute the end-to-end tests (aka. LearningTest) in all supported environments
  - [ ] Fix any major issues found and repeat the end-to-end tests
- [ ] Build the executables for [Ubuntu/Debian](
- [ ] Update the techical repo (https://github.com/khiopsml/khiops-windows-install-assets)
  - [ ] Update the visualization app version
  - [ ] Update the co-visualization app version
  - [ ] Update the 
- [ ] Git changes 
  - [ ] Merge `dev` into `main` (via PR)
  - [ ] Tag main with the version (ex. `v10.2.1`, see versioning)
  - [ ] Create branch `v10.2.1-hotfix` branched from the tagged commit in `main`
  - [ ] Rebase `dev` onto main
```