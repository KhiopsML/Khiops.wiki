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