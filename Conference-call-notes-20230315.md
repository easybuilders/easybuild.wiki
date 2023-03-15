(back to [[Conference calls]])

Notes on the **218th** EasyBuild conference call, Wednesday 15 March 2023 (16:00 UTC)

#### Attendees

List of attendees (XXX):

* Simon Branford (Univ. of Birmingham, UK)
* Alex Domingo (Vrije Universiteit Brussel, Belgium)
* Jasper Grimm (University of York, UK)
* Kenneth Hoste (HPC-UGent, Belgium)
* Mikael Öhman (Chalmers University of Technology, Sweden)
* Åke Sandgren (Umeå University, Sweden)
* Sam
* Jörg
* Lars
* Jure
* Kurt
* Bart
* Pedro
* Sebastien
* Abhishek Mukherjee



* Frank Everdij (TU Delft, Netherlands)
* André Gemünd (Fraunhofer SCAI, Germany)
* Jorge Guerra (Universidad Politécnica de Madrid, Spain)
* Sven Hansen (RWTH, Germany)
* Thomas Hoffman (EMBL Heidelberg, Germany)
* Adam Huffman (Big Data Institute, Oxford, UK)
* Jan-Patrick Lehr (AMD)
* Jakub Kropáček (IT4Innovations, Czech Republic)
* Emily Loomeijer (TU Eindhoven, Netherlands)
* Kurt Lust (UAntwerpen, Belgium + LUMI User Support Team)
* Sebastien Moretti (SIB, Switzerland)
* Jurij Pečar (EMBL, Germany) 
* Jörg Saßmannshausen (Imperial College London, UK)
* Alain van Hoof (TU Eindhoven, Netherlands)
* Robin Verschoren (UAntwerpen, Belgium)



#### Agenda

* overview of recent developments + outlook to next EasyBuild release
* Q&A

### Recent developments

* release timeline
  * latest release: EasyBuild v4.7.0 (9 Jan 2023)
  * ETA next release (EasyBuild v4.7.1): ASAP
      * "next release (4.7.1)" milestones are being cleaned up
      * framework: https://github.com/easybuilders/easybuild-framework/milestone/97
      * easyblocks: https://github.com/easybuilders/easybuild-easyblocks/milestone/86
      * easyconfigs (needs to be cleaned up): https://github.com/easybuilders/easybuild-easyconfigs/milestone/90
* recent changes
    * **docs**
        * ...
    * **framework**
      * *bug fixes*
        * ...
      * *enhancements*
        * ...
      * *changes*
        * ...
      * *docs*
        * ...
    * **easyblocks**
      * *bug fixes*
        * fix `$JULIA_DEPOT_PATH` in installation of multiple JuliaPackage extensions ([PR #2869](https://github.com/easybuilders/easybuild-easyblocks/pull/2869))
        * show template values of exts_default_options in PythonBundle ([PR #2874](https://github.com/easybuilders/easybuild-easyblocks/pull/2874))
        * handle templating correctly in `CMakeMake` when playing with `configopts` ([PR #2882](https://github.com/easybuilders/easybuild-easyblocks/pull/2882))
            * [PR #2885](https://github.com/easybuilders/easybuild-easyblocks/pull/2885) with alternative fix was closed
        * avoid crash in test step of PyTorch easyblock if runtest is not a command ([PR #2883](a))
        * update scipy easyblock to copy `PKG-INFO` to `scipy-<version>.egg-info` when installing with Meson/Ninja ([PR #2903 ](https://github.com/easybuilders/easybuild-easyblocks/pull/2903))
      * *enhancements*
        * modify logic in QScintilla easyblock to find the PyQt5 sipdir in more places ([PR #2868](https://github.com/easybuilders/easybuild-easyblocks/pull/2868))
        * add sanity check command for scipy using '`pip list`' ([PR #2903 ](https://github.com/easybuilders/easybuild-easyblocks/pull/2903))
      * *updates*
        * update Trilinos easyblock to support Trilinos v13.x ([PR #2900](https://github.com/easybuilders/easybuild-easyblocks/pull/2900))
            * makes build of Trilinos a lot less painful by allowing to easy opt-out of building cross-product of all possible configuration options
      * *changes*
        * ...
      * new software
        * ...
    * **easyconfigs**
      * *~75 easyconfig PRs were merged since last conf call*
      * *bug fixes*
        * replace `src` include path with installation dir for HDF5 ([PR #17469](https://github.com/easybuilders/easybuild-easyconfigs/pull/17469) + [PR #17488](https://github.com/easybuilders/easybuild-easyconfigs/pull/17488))
            * required for DIRAC
        * disable Python support for OTF2 v2.2, since we're not including Python 2.x as dependency ([PR #17499](https://github.com/easybuilders/easybuild-easyconfigs/pull/17499))
        * add patch for Qt5 5.12.2 with `GCCcore/11.2.0` to fix template bug ([PR #17464](https://github.com/easybuilders/easybuild-easyconfigs/pull/17464))
        * update homepage and source urls of DFT-D3 ([PR #17528](https://github.com/easybuilders/easybuild-easyconfigs/pull/17528))
        * use Binary easyblock for ANIcalculator to prevent RPATH sanity check failures ([PR #17536](https://github.com/easybuilders/easybuild-easyconfigs/pull/17536))
      * *enhancements*
        * combine errors of extension patch check into a single failure ([PR #17286](https://github.com/easybuilders/easybuild-easyconfigs/pull/17286))
        * add missing zstd dep to Boost ([PR #17482](https://github.com/easybuilders/easybuild-easyconfigs/pull/17482))
      * *(noteworthy) new software*
        * ...
      * *noteworthy software updates*
        * AlphaFold 2.3.0 ([PR #16874](https://github.com/easybuilders/easybuild-easyconfigs/pull/16874))
        * Trilinos 13.4.1 ([PR #17448](https://github.com/easybuilders/easybuild-easyconfigs/pull/17448))
        * scikit-learn 1.2.1 w/ `foss/2022b` ([PR #17456](https://github.com/easybuilders/easybuild-easyconfigs/pull/17456))
      * changes
        * add deprecation notice to `RPackage` extensions with relative paths in `start_dir` ([PR #2879](https://github.com/easybuilders/easybuild-easyblocks/pull/2879))
* work in progress
    * **docs**
        * project starts to review all documentation pages, and update/extend them where needed
            * https://github.com/orgs/easybuilders/projects/17
        * add light theme + support for switching between dark/light theme ([PR #117](https://github.com/easybuilders/easybuild-docs/pull/117))
    * **framework**
      * *reported bugs / bug fixes*
        * Python packages are being installed to `local/lib/python*/dist-packages` due to tweaks to `sysconfig.py` in OS ([issue #4128](https://github.com/easybuilders/easybuild-framework/issues/4128))
        * fix typo in condition guarding installation of GitHub token in CI workflow to run unit tests ([PR #4216](https://github.com/easybuilders/easybuild-framework/pull/4216))
            * to fix *tests that require GitHub token are always skipped in CI due to silly typo in GitHub Actions workflow* ([issue #4214](https://github.com/easybuilders/easybuild-framework/issues/4214))
            * work-in-progress because using `$GITHUB_TOKEN` that is provided by default doesn't seem to be working...
        * EasyBuild just prints the name and version when trying to install the latest version (because `$EASYBUILD_VERSION` is defined) ([issue #4224](https://github.com/easybuilders/easybuild-framework/issues/4224))
      * *enhancements*
        * fixes/enhancements w.r.t. checksums ([PR #4159](https://github.com/easybuilders/easybuild-framework/pull/4159), [PR #4150](https://github.com/easybuilders/easybuild-framework/pull/4150), [PR #4164](https://github.com/easybuilders/easybuild-framework/pull/4164))
        * enhance documentation of checksums easyconfig parameter ([docs PR #853](https://github.com/easybuilders/easybuild-docs/pull/104))
        * add suport for `modunloadmsg` easyconfig parameter ([PR #4223](https://github.com/easybuilders/easybuild-framework/pull/4223))
      * *changes*
        * ...
    * **easyblocks**
      * bug reports/fixes
        * fix finding of failed tests in output of PyTorch test step ([PR #2859](https://github.com/easybuilders/easybuild-easyblocks/pull/2859))
      * enhancements
        * enhance Python easyblock to create non-versioned symlink for `python-config` + check for `bin/python` and `bin/python-config` in sanity check ([PR #2904](https://github.com/easybuilders/easybuild-easyblocks/pull/2904))
      * *updates*
        * fix TensorFlow easyblock for new versions of Bazel & TensorFlow ([PR #2854](https://github.com/easybuilders/easybuild-easyblocks/pull/2854))
        * update ESMF easyblock for versions >= 8.4, due to changed structure and naming of their Python bindings ([PR #2875](https://github.com/easybuilders/easybuild-easyblocks/pull/2875))
      * new software
        * custom easyblock for RAxML ([PR #2180](https://github.com/easybuilders/easybuild-easyblocks/pull/2180))
        * new generic easyblock for installing Rust crates with cargo ([WIP PR#2902](https://github.com/easybuilders/easybuild-easyblocks/pull/2902))
      * *changes*
        * ...
    * **easyconfigs**
      * **still close to 800 open easyconfig PRs...**
      * questions
        * PyTorch packages collected into single easyconfig, e.g. torchvision as extension? ([PR #17489](https://github.com/easybuilders/easybuild-easyconfigs/issues/17489))
      * bug fixes/reports
        * fix configure step for ELSI 2.5.0+ (and add missing foss versions) ([PR #17288](https://github.com/easybuilders/easybuild-easyconfigs/pull/17288))
        * Julia: user depot not accesible with Pkg.add ([issue #17455](https://github.com/easybuilders/easybuild-easyconfigs/issues/17455))
      * enhancements
        * ...
      * *new software*
        * see https://github.com/easybuilders/easybuild-easyconfigs/labels/new
      * *noteworthy software updates*
        * CP2K v9.1 & v2022.1 for foss 2022a ([PR #16007](https://github.com/easybuilders/easybuild-easyconfigs/pull/16007))
        * TensorFlow 2.9.1 ([PR #16008](https://github.com/easybuilders/easybuild-easyconfigs/pull/16008)) + v2.11.0 ([PR #17241](https://github.com/easybuilders/easybuild-easyconfigs/pull/17241))
        * PyTorch 1.13.1 ([PR #17155](https://github.com/easybuilders/easybuild-easyconfigs/pull/17155) + [PR #17156](https://github.com/easybuilders/easybuild-easyconfigs/pull/17156))
        * `WRF` v4.4.1 with `foss/2022.10` ([PR #16835](https://github.com/easybuilders/easybuild-easyconfigs/pull/16835))
          * should be updated to `foss/2022b`
          * requires netCDF ([PR #16834](https://github.com/easybuilders/easybuild-easyconfigs/pull/16834))
      * changes
        * ...

### Q&A

* support for creating a template easyconfig
    * see https://github.com/easybuilders/easybuild-easyconfigs/blob/develop/easybuild/easyconfigs/TEMPLATE.eb
    * see old PR https://github.com/easybuilders/easybuild-framework/pull/2665
* call for test report in CuPy [PR #17526](https://github.com/easybuilders/easybuild-easyconfigs/pull/17526)
    * failing tests on A40 GPUs, off by 4 errors?!