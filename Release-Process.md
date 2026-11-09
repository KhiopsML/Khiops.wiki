# Release Checklist

_Note: [At the bottom of this page](https://github.com/KhiopsML/khiops/wiki/Release-Process#release-checklist-code) of this page you'll find the markdown source of this checklist to paste it in a release issue_

- **Preparation**
  - [ ] Create a `prepare-release-x.y.z` branch, based on the `main` (or `main-v10`) branch; check out the `prepare-release-x.y.z` branch
  - [ ] Update the `README.txt` and `WHATSNEW.txt` in the `packaging/common/khiops` directory
  - [ ] Update the [PDF documentation][pdf-docs]
  - [ ] Update the technical repository [khiops-win-install-assets][win-install-assets]
    - Update the versions of all assets that require an update, namely:
      - Khiops PDF Docs
      - Java JRE installer
      - MS MPI installer
  - [ ] Update the windows assets tag/version on the windows installer action (pack-nsis.yml)
  - [ ] Update Khiops version to `x.y.z-(a|b|rc).w` in the `src/Learning/KWUtils/KWKhiopsVersion.h` header file
  - [ ] Create PR on the `prepare-release-x.y.z` branch and have it reviewed
  - [ ] Once the PR is approved, merge it into the `main` branch
  - [ ] Create the `x.y.z-(a|b|rc).w` pre-release tag on the `main` branch (see [Versioning][versioning])
    - Example: `git tag 10.2.1-a.1 main`
- **Full Test Loop**
  - [ ] Push the `x.y.z-(a|b|rc).w` pre-release tag
    - Example: `git push origin tag 10.2.1-a.1`
    - This will create a pre-release entry in the [release section][khiops-releases] with all the
    the CICD generated packages
  - [ ] Publish the Conda packages `x.y.z` to the `conda-forge` Conda channel. [See the dedicated conda section](#publish-the-conda-packages-xyz-to-the-conda-forge-conda-channel)
  - [ ] Publish the pip packages on test.pypi:
      - run the manual action "pip packaging, choose the current tag as input for `branch`and `testpypi` as `python repository`.
  - [ ] Test the conda packages with the manual action `Test Conda Packages`.
  - [ ] Execute the end-to-end tests (aka. `LearningTest`) in all supported environments
    - If there are major issues, fix them (making issues, PRs) and go back to "Create pre-release tag..."
  - [ ] Execute the [manual tests for the GUI packages][manual-tests]

- **Finalize the Release**
  - [ ] Update `src/Learning/KWUtils/KWKhiopsVersion.h` to the final release tag x.y.z
  - [ ] Create the final release tag (see also [Versioning][versioning]):
      - Tag the `main` branch (`git tag x.y.z main` then `git push origin tag x.y.z`)
      - This will create a pre-release entry in the [release section][khiops-releases] with all the
    the CICD generated packages
  - [ ] Sign windows installer: 
      - Run the [Windows installer workflow][win-installer-wf] from the tag, checking the 'Sign installer and binaries' box. 
      - It will replace the windows installer in the release with a signed one.
  - [ ] Copy and paste the release notes from `packaging/common/khiops/WHATSNEW.txt` to in the new
        [github release entry][khiops-releases]
  - [ ] Remove any packages that haven't been deemed to release
    - We create more packages than we release for testing purposes (viz. `kni-transfer`)
  - [ ] Publish the Conda packages `x.y.z` to the `conda-forge` Conda channel. [See the dedicated conda section](#publish-the-conda-packages-xyz-to-the-conda-forge-conda-channel)
  - [ ] Publish the pip packages on pypi with **signed** binaries:
      - run the manual action "pip packaging, choose the current tag as input for `branch`, `pypi` as `python repository` and check the box for `Sign Windows binaries ...`
  - [ ] Publish the pip packages on test.pypi to facilitate the downstream CI/CD processes for enabler packaging / delivery:
      - run the manual action "pip packaging", choose the current tag as input for `branch`and `testpypi` as `python repository`.
  - [ ] Set release as "latest"; unset its "pre-release" status
  - [ ] Update the [KNI tutorial](https://github.com/KhiopsML/KNI-tutorial) repository by running the workflow `update-kni-tutorial` from the tag you just created. 
  - [ ] Release the Linux packages on DCR (with the help of the gitlab repository `release_khiops_packages`) 
  - [ ] Release enabler: `khiops-python`,
  - [ ] Release enabler: `khiops-docker`,
  - [ ] Release enabler: `khiops-notebook`.
    - **At this point the update of the website is unblocked**

#### Publish the Conda packages `x.y.z` to the `conda-forge` Conda channel:
  - [ ] Create a _personal_ fork of the GitHub repository `https://github.com/conda-forge/khiops-binaries-feedstock`;
  - [ ] Create new branch `update-version-to-x-y-z` on the `khiops-binaries-feedstock` personal fork
  - [ ] Update the following fields in a new branch in the `khiops-binaries-feedstock/recipe/meta.yaml` file:
    - `khiops_version`, to `x.y.z`
    - `source: sha256`, to the result of running the `sha256` command on the sources tarball of the GitHub release associated to the `x.y.z`tag:
         ```bash
         curl -sL  https://github.com/KhiopsML/khiops/archive/refs/tags/x.y.z.tar.gz | openssl sha256 | awk '{print $NF}'
         ```
    - [ ] Update the `channel_targets: - conda-forge <label>`, to `<label>` set to `main` (for official releases) or `rc` (for pre-releases) in the `recipes/conda_build_config.yaml`
    - [ ] Create new pull request on the newly-created Git branch in the `khiops-binaries-feedstock` repository
    - [ ] Ask to re-render the repository according to the PR (follow the instructions on the PR).

[khiops-releases]: https://github.com/KhiopsML/khiops/releases
[manual-tests]: https://github.com/KhiopsML/khiops/wiki/Release-Process#manual-testing-procedure
[pdf-docs]: https://github.com/khiopsml/khiops-pdf-docs
[versioning]: https://github.com/KhiopsML/khiops/wiki/Release-Process#versioning
[win-install-assets]: https://github.com/khiopsml/khiops-win-install-assets
[win-installer-wf]: https://github.com/KhiopsML/khiops/actions/workflows/pack-nsis.yml

# Versioning

## Khiops Core
The versioning scheme for Khiops has the following format `MAJOR.MINOR.PATCH{-PRE_RELEASE.PR_INCREMENT}` where
- `MAJOR` is a number and marks a major release. It contains major and minor features, API changes (probably) and bug fixes.
- `MINOR` is a number and marks a minor release. It contains minor features and bug fixes.
- `PATCH` is a number and marks a patch release. It contains only bug fixes.
- `PRE_RELEASE` is one of `a`, `b`, `rc` marks a pre-release status:
  - `a` is an Alpha "release" : A stable version of the code that may be released for private testing.
  - `b` is a Beta release : A release for public testing.
  - `rc` is a Release Candidate : a candidate for a release. If we find no major bugs it may become a definitive release.
- `PR_INCREMENT`: Numerical increment for a pre-release.

Any `MAJOR`, `MINOR` and `PATCH` release is widely available, so any enabler such as `khiops-python` or `khiops-docker` must be upgraded to complete the release. 

After the final release for a major series, the subsequent versions are all alpha until the beta for the next version is declared.
For example:
The last version of the 10 series is 10.3.x and the development versions are 11.0.0-b.0 until the new major release alpha version are available.

Unlike the major versions, the pre-release are not intended to be accessible permanently. The github release containing the pre-release will be removed when the next (pre-)release will be released (although the git tag will remain).

Note about packages version: when a change appears in the package itself (no change in the binaries), a new minor version is released. It is for instance the case when the windows installer updates a new version of the khiops visualization tool. 

## Khiops Enablers
Enablers should use the Khiops version as an anchor and add a suffix to build their own versions.

- `khiops-python`: https://github.com/KhiopsML/khiops-python/blob/main/CONTRIBUTING.md#versioning
- `khiops-docker`: TBD
- `khiops-visualization`: TBD (Execption to the rule)

## Drivers
The driver version starts with the version of the driver API. API version 0 is defined by Khiops 10.0.0 in the file [SystemFileDriver.h](https://github.com/KhiopsML/khiops/blob/10.0.0/src/Norm/base/SystemFileDriver.h).

## Git Tags
Tags for releases are only on the `main` branch. Tags for pre-release may ocasionally go in a feature branch.
Currently, they trigger the creation of an entry in the "Releases" section of the GitHub repository. This entry contain all linux and windows packages. If some of them do not pass the end-to-end tests they should be removed from a final release.

Avoid deleting tags that are not alpha releases, as downstream packages (eg. `khiops-python`) may depend on them.


# Manual Testing Procedure
Below you'll find the checklists describe the manual tests for the Khiops packages to execute upon release.
Each step has variants specified as sub-bullets.

The result of each step should be report as
- OK
- Ok with warning:
  - It works but there is a strange behavior or popup 
    - We should think of a warning to put in the installation guide or troubleshooting section
- KO
  - Give the maximum context information to the developers to reproduce the problem



## Windows

The checklist below should be performed on the following system combinations:

Versions:
- Windows 10
- Windows 11

Machine Types:
- Personal/Home Machine
- Orange IT's machines

### Checklist

- Check that the download link in https://khiops.org works correctly
  - with Chrome
  - with Edge
  - with Firefox
- Execute the installer
  - by right clicking the installer and selecting "Execute as administrator" 
  - by double clicking the installer exe (not equivalent when done with a normal user)
    - check that it is signed by Orange and not "Unknown Publisher"/"Editeur Inconnu"
- Select the installation directory
  - the default `C:\Program Files\khiops`
  - one within the user home directory (ex: `C:\Users\<USERNAME>\khiops`)
  - another directory (ex: `C:\Temp\khiops`, `C:\Applications\khiops`)
- Launch the Khiops applications
  - From the start menu
  - From the desktop icon 
  - From the shortcut of the installation directory
- Check the version and year date (ex: 2024) of the tool and in the documentation
  - From the application menu `Help/About Khiops...`
  - In the text documents available in the installation directory: `LICENSE.txt`, `README.txt`, `WHATSNEW.txt`
  - In the pdf documents available in `doc` sub-directory of the installation directory: guides and tutorial
- Check in the application:
  - That the menu "Open Dictionary File..." opens in `C:\Users\Public\khiops_data\samples`
  - That `Adult` supervised analysis works fine
  - That the resulting `AllReports.khj` work fine with the Khiops Visualization
- Uninstall the application
  - From the start menu
  - From the "Apps & Features"/"Applications et Fonctionnalités" pane in the settings
- Check that the files were removed
  - The installation dir
  - The `C:\Users\Public\khiops_data\samples` directory
    - But that any user generated files in the above `Adult` analysis have not been removed
- Install/Reinstall
  - Uninstall everything if necessary
  - Install once with whatever method
  - Install again
    - in the same directory
    - in another directory
  - Check that:
    - a popup saying that "Khiops is already installed" appears and accept. 
    - when installing another directory the old was removed.

## Linux


The checklist below should be performed on the following system combinations:

OS:
- Ubuntu 20.04
- Ubuntu 22.04
- Ubuntu 24.04
- Debian 11
- Debian 12
- Debian 13
- Rocky Linux 8
- Rocky Linux 9

### Checklist
- Install with the proper method in each OS
- Check output of `khiops_env`:
  ```sh
  khiops_env --env
  ```
- Use Docker images to seamlessly test on several Linux distributions. To do this execute the following manipulations on the _host_ system (where Docker is launched from):
  ```sh
  # Enable X clients to connect from any host (not only localhost)
  xhost +

  # Display graphics windows from the Docker container on the same screen address as the host computer
  # Share UNIX sockets between the Xorgs of the host and Docker container
  docker run -it --network=host -e DISPLAY=$DISPLAY -v  /tmp/.X11-unix:/tmp/.X11-unix:ro os_codename:os_version

  # After Docker session is finished, secure access to the host's X server again
  xhost -
  ```
  Then install and launch the Khiops desktop application from the shell as usual.
- Launch the Khiops applications
  - From the start menu
  - From the desktop icon (?)
  - From a shell session (in Docker containers), via the `khiops` and `khiops_coclustering` commands
- Check in the application:
  - That the menu "Open Dictionary File..." opens in `/usr/bin` (or in the current directory where the `khiops` / `khiops_coclustering` command was launched)
  - That `Adult` supervised analysis works fine in `khiops`
  - That the resulting `AllReports.khj` work fine with the Khiops Visualization, launched on the _host_ machine if tests are done in Docker containers
  - That `khiops -v`, `khiops -s` work, when launched from a shell
  - That, when launched without arguments, or with any argument except for `-b`, `-s` or `-v`, in a shell in a Docker without display enabled, `khiops` and `khiops_coclustering` output `GUI is not available, please use the '-b' flag` is generated; if a non-existing argument is passed alongside with `-b`, then the command's help is displayed.
- Uninstall the application
- Check that the files were removed
  - `MODL*` `khiops` and `khiops_env` `khiops-coclustering` from `/usr/bin`
  - `norm.jar`, `khiops.jar` from `/usr/share/khiops`, along with this directory as well


# Release Checklist Code
```md
- **Preparation**
  - [ ] Create a `prepare-release-x.y.z` branch, based on the `main` (or `main-v10`) branch; check out the `prepare-release-x.y.z` branch
  - [ ] Update the `README.txt` and `WHATSNEW.txt` in the `packaging/common/khiops` directory
  - [ ] Update the [PDF documentation][pdf-docs]
  - [ ] Update the technical repository [khiops-win-install-assets][win-install-assets]
    - Update the versions of all assets that require an update, namely:
      - Khiops PDF Docs
      - Java JRE installer
      - MS MPI installer
  - [ ] Update the windows assets tag/version on the windows installer action (pack-nsis.yml)
  - [ ] Update Khiops version to `x.y.z-(a|b|rc).w` in the `src/Learning/KWUtils/KWKhiopsVersion.h` header file
  - [ ] Create PR on the `prepare-release-x.y.z` branch and have it reviewed
  - [ ] Once the PR is approved, merge it into the `main` branch
  - [ ] Create the `x.y.z-(a|b|rc).w` pre-release tag on the `main` branch (see [Versioning][versioning])
    - Example: `git tag 10.2.1-a.1 main`
- **Full Test Loop**
  - [ ] Push the `x.y.z-(a|b|rc).w` pre-release tag
    - Example: `git push origin tag 10.2.1-a.1`
    - This will create a pre-release entry in the [release section][khiops-releases] with all the
    the CICD generated packages
  - [ ] Publish the Conda packages `x.y.z` to the `conda-forge` Conda channel. [See the dedicated conda section](#publish-the-conda-packages-xyz-to-the-conda-forge-conda-channel)
  - [ ] Publish the pip packages on test.pypi:
      - run the manual action "pip packaging", choose the current tag as input for `branch`and `testpypi` as `python repository`.
  - [ ] Test the conda packages with the manual action `Test Conda Packages`.
  - [ ] Execute the end-to-end tests (aka. `LearningTest`) in all supported environments
    - If there are major issues, fix them (making issues, PRs) and go back to "Create pre-release tag..."
  - [ ] Execute the [manual tests for the GUI packages][manual-tests]

- **Finalize the Release**
  - [ ] Update `src/Learning/KWUtils/KWKhiopsVersion.h` to the final release tag x.y.z
  - [ ] Create the final release tag (see also [Versioning][versioning]):
      - Tag the `main` branch (`git tag x.y.z main` then `git push origin tag x.y.z`)
      - This will create a pre-release entry in the [release section][khiops-releases] with all the
    the CICD generated packages
  - [ ] Sign windows installer: 
      - Run the [Windows installer workflow][win-installer-wf] from the tag, checking the 'Sign installer and binaries' box. 
      - It will replace the windows installer in the release with a signed one.
  - [ ] Copy and paste the release notes from `packaging/common/khiops/WHATSNEW.txt` to in the new
        [github release entry][khiops-releases]
  - [ ] Remove any packages that haven't been deemed to release
    - We create more packages than we release for testing purposes (viz. `kni-transfer`)
  - [ ] Publish the Conda packages `x.y.z` to the `conda-forge` Conda channel. [See the dedicated conda section](#publish-the-conda-packages-xyz-to-the-conda-forge-conda-channel)
  - [ ] Publish the pip packages on pypi with **signed** binaries:
      - run the manual action "pip packaging", choose the current tag as input for `branch`, `pypi` as `python repository` and check the box for `Sign Windows binaries ...`
  - [ ] Publish the pip packages on test.pypi to facilitate the downstream CI/CD processes for enabler packaging / delivery:
      - run the manual action "pip packaging", choose the current tag as input for `branch`and `testpypi` as `python repository`.
  - [ ] Set release as "latest"; unset its "pre-release" status
  - [ ] Update the [KNI tutorial](https://github.com/KhiopsML/KNI-tutorial) repository by running the workflow `update-kni-tutorial` from the tag you just created. 
  - [ ] Release the Linux packages on DCR (with the help of the gitlab repository `release_khiops_packages`) 
  - [ ] Release enabler: `khiops-python`,
  - [ ] Release enabler: `khiops-docker`
  - [ ] Release enabler: `khiops-notebook`.
    - **At this point the update of the website is unblocked**

#### Publish the Conda packages `x.y.z` to the `conda-forge` Conda channel:
  - [ ] Create a _personal_ fork of the GitHub repository `https://github.com/conda-forge/khiops-binaries-feedstock`;
  - [ ] Create new branch `update-version-to-x-y-z` on the `khiops-binaries-feedstock` personal fork
  - [ ] Update the following fields in a new branch in the `khiops-binaries-feedstock/recipe/meta.yaml` file:
    - `khiops_version`, to `x.y.z`
    - `source: sha256`, to the result of running the `sha256` command on the sources tarball of the GitHub release associated to the `x.y.z`tag:
         ```bash
         curl -sL  https://github.com/KhiopsML/khiops/archive/refs/tags/x.y.z.tar.gz | openssl sha256 | awk '{print $NF}'
         ```
    - [ ] Update the `channel_targets: - conda-forge <label>`, to `<label>` set to `main` (for official releases) or `rc` (for pre-releases) in the `recipes/conda_build_config.yaml`
    - [ ] Create new pull request on the newly-created Git branch in the `khiops-binaries-feedstock` repository
    - [ ] Ask to re-render the repository according to the PR (follow the instructions on the PR).

[khiops-releases]: https://github.com/KhiopsML/khiops/releases
[manual-tests]: https://github.com/KhiopsML/khiops/wiki/Release-Process#manual-testing-procedure
[pdf-docs]: https://github.com/khiopsml/khiops-pdf-docs
[versioning]: https://github.com/KhiopsML/khiops/wiki/Release-Process#versioning
[win-install-assets]: https://github.com/khiopsml/khiops-win-install-assets
[win-installer-wf]: https://github.com/KhiopsML/khiops/actions/workflows/pack-nsis.yml
```


