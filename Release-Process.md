# Versioning
The versioning scheme for Khiops has the following format `MAJOR.MINOR.PATCH{-PRE_RELEASE}` where
- `MAJOR` is a number and marks a major release. It surely contains major and minor features, API changes (probably) and bug fixes.
- `MINOR` is a number and marks a minor release. It contains minor features and bug fixes.
- `PATCH` is a number and marks a patch release. It contains only bug fixes.
- `PRE_RELEASE` is one of `a`, `b`, `rc` followed by a number and marks a pre-release status:
  - `a` is an Alpha release : TBD
  - `b` is a Beta release : TBDI
  - `rc` is a Release Candidate : TBD

# Release Checklist Template

_You may copy this release checklist in a release issue add ad-hoc tasks for a specific release._
```md
- [ ] CI Tests must all pass all tests
- [ ] Massive tests (LearningTest) must pass in all supported platforms
- [ ] Git changes 
  - [ ] Merge `dev` into `main` (via PR)
  - [ ] Tag main with the version (ex. `v10.2.1`, see versioning)
  - [ ] Create branch `v10.2.1-hotfix` branched from the tagged commit in `main`
  - [ ] Rebase `dev` onto main
```