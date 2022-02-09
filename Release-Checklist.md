Do these things when making a new buildstockbatch X.Y release.

* [ ] Make a `release_vX.Y` branch for your release changes.
* [ ] Update `__version__.py` to reflect the new release version.
* [ ] Create changelog for the new version. 
  * [ ] Copy `docs/changelog/changelog_dev.rst` to `docs/changelog/changelog_X_Y.rst`.
  * [ ] Remove the example change, update version names, and release date in `changelog_X_Y.rst`
  * [ ] Clear out the dev changelog for the next version.
  * [ ] Add a link to TOC in `docs/changelog/index.rst`
* [ ] Write a migration guide for the new version. Link from TOC.
* [ ] Build docs locally and ensure they render correctly.
* [ ] On your local machine
  * [ ] Create a new environment
  * [ ] Install the buildstockbatch
  * [ ] Run a batch locally using `buildstock_docker`.
* [ ] On Eagle
  * [ ] Download the new default singularity image.
  * [ ] Build a new environment
  * [ ] Run a test batch
* [ ] Tag release, make release in GitHub
* [ ] Update RTD to include latest release
* [ ] Build environment for release on Eagle