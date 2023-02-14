(back to [[Conference calls]])

Notes on the **216th** EasyBuild conference call, Wednesday 15 February 2023 (16:00 UTC)

#### Attendees

List of attendees (XXX):

* Kenneth Hoste (HPC-UGent)

* Simon Branford (Univ. of Birmingham, UK)
* Alex Domingo (Vrije Universiteit Brussel, Belgium) 
* Jasper Grimm (University of York, UK)
* Adam Huffman (Big Data Institute, Oxford, UK)
* Kurt Lust (UAntwerpen & LUST)
* Sebastien Moretti (SIB, Switzerland)
* Jakub Kropáček (IT4Innovations, Czech Republic)
* Jurij Pečar (EMBL, Germany) 
* Mikael Öhman (Chalmers University of Technology, Sweden)
* Åke Sandgren (Umeå University, Sweden)

#### Agenda

* overview of recent developments + outlook to next EasyBuild release
* Q&A

### Recent developments

* release timeline
  * latest release: EasyBuild v4.7.0 (9 Jan 2023)
  * ETA next release (EasyBuild v4.7.1): mid Feb'23
* recent changes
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
        * ...
      * *enhancements*
        * ...
      * *updates*
        * ...
      * *changes*
        * ...
      * new software
        * ...
    * **easyconfigs**
      * *~XXX easyconfig PRs were merged since last conf call*
      * *bug fixes*
        * ...
      * *enhancements*
        * ...
      * *(noteworthy) new software*
        * ...
      * *noteworthy software updates*
        * ...
      * changes
        * ...
* work in progress
    * **framework**
      * *reported bugs / bug fixes*
        * Python packages are being installed to `local/lib/python*/dist-packages` due to tweaks to `sysconfig.py` in OS ([issue #4128](https://github.com/easybuilders/easybuild-framework/issues/4128))
        * check type of `versionsuffix` value in `det_full_ec_version`, and raise useful error message if it's not a string ([PR #4184](https://github.com/easybuilders/easybuild-framework/pull/4184))
        * use skip markers and `skipTest` in tests ([PR #4188](https://github.com/easybuilders/easybuild-framework/pull/4188))
        * reduce number of CI jobs by testing for Lua and Tcl module syntax in a single CI job ([PR #4192](https://github.com/easybuilders/easybuild-framework/pull/4192))
        * dependencies of first build are still loaded for all next builds with an easystack file ([issue #4194](https://github.com/easybuilders/easybuild-framework/issues/4194))
        * using multiple PRs in `--from-pr` gives symlink error when combined with `--copy-ec` ([issue #4197](https://github.com/easybuilders/easybuild-framework/issues/4197))
      * *enhancements*
        * fixes/enhancements w.r.t. checksums ([PR #4159](https://github.com/easybuilders/easybuild-framework/pull/4159), [PR #4150](https://github.com/easybuilders/easybuild-framework/pull/4150), [PR #4164](https://github.com/easybuilders/easybuild-framework/pull/4164))
        * allow to directly import `EasyConfig` constants from the module ([PR #4144](https://github.com/easybuilders/easybuild-framework/pull/4144))
        * providing `OS_LIBCUDA_FOUND` and `GPU_AVAILABLE` type constants to easyconfigs for convenient checking ([issue #4183](https://github.com/easybuilders/easybuild-framework/issues/4183))
        * make `--search` aware of extensions ([issue #4189](https://github.com/easybuilders/easybuild-framework/issues/4189))
        * add pre/post extension hook (triggered before/after individual extension installations) ([PR #4193](https://github.com/easybuilders/easybuild-framework/pull/4193), fixes [issue #4191](https://github.com/easybuilders/easybuild-framework/issues/4191))
          * adding `pre_extension_hook` is confusing w.r.t. existing `pre_extensions_hook`
          * better naming?
            * `pre_install_extension_hook`?
            * `pre_single_extension_hook`?
            * other suggestions?
        * enhance documentation of checksums easyconfig parameter ([docs PR #853](https://github.com/easybuilders/easybuild-docs/pull/104))
      * *changes*
        * ...
    * **easyblocks**
      * bug reports/fixes
        * fix finding of failed tests in output of PyTorch test step ([PR #2859](https://github.com/easybuilders/easybuild-easyblocks/pull/2859))
        * fix `JULIA_DEPOT_PATH` in installation of multiple `JuliaPackage` extensions ([PR #2869](https://github.com/easybuilders/easybuild-easyblocks/pull/2869))
      * enhancements
        * allow use of `test_cmd` without `runtest` for `ConfigureMake` ([PR #2837](https://github.com/easybuilders/easybuild-easyblocks/pull/2837))
        * enhance `CMakeMake` easyblock to run `ctest` command if `runtest` is `True` ([PR #2838](https://github.com/easybuilders/easybuild-easyblocks/pull/2838))
        * modified the logic to find the PyQt5 sipdir in more places ([PR #2868](https://github.com/easybuilders/easybuild-easyblocks/pull/2868))
      * *updates*
        * update `scipy` easyblock for scipy >= 1.9 to correctly configure BLAS/LAPACK library to use via Meson ([PR #2862](https://github.com/easybuilders/easybuild-easyblocks/pull/2862))
        * fix TensorFlow easyblock for new versions of Bazel & TensorFlow ([PR #2854](https://github.com/easybuilders/easybuild-easyblocks/pull/2854))
        * update IPP easyblock to support versions >= 2021.2 ([PR #2672](https://github.com/easybuilders/easybuild-easyblocks/pull/2672))
      * new software
        * ...
      * *changes*
        * ...
    * **easyconfigs**
      * **still close to 800 open easyconfig PRs...**
      * bug fixes/reports
        * fix patch for TensorFlow 2.5+ on ARM ([PR #17101](https://github.com/easybuilders/easybuild-easyconfigs/pull/17101))
        * ELPA repos changed address ([issue #17162](https://github.com/easybuilders/easybuild-easyconfigs/issues/17162))
        * in-place update of R extension spatial-7.3-14.tar.gz ([issue #17233](https://github.com/easybuilders/easybuild-easyconfigs/issues/17233))
        * add pmix patch to iomkl OpenMPI 4.1.1 ([PR #17240](https://github.com/easybuilders/easybuild-easyconfigs/pull/17240))
        * source tarball for XZ 5.2.7 no longer available ([issue #17157](https://github.com/easybuilders/easybuild-easyconfigs/issues/17162))
      * enhancements
        * ...
      * *new software*
        * see https://github.com/easybuilders/easybuild-easyconfigs/labels/new
        * Finder ([PR #16910](https://github.com/easybuilders/easybuild-easyconfigs/pull/16910))
      * *noteworthy software updates*
        * CP2K v9.1 & v2022.1 for foss 2022a ([PR #16007](https://github.com/easybuilders/easybuild-easyconfigs/pull/16007))
        * TensorFlow 2.9.1 ([PR #16008](https://github.com/easybuilders/easybuild-easyconfigs/pull/16008))
        * `SciPy-bundle` v2022.11 with `foss/2022.10` ([PR #16912](https://github.com/easybuilders/easybuild-easyconfigs/pull/16912))
          * WIP because requires update to `scipy` easyblock (see [easyblock PR #2862](https://github.com/easybuilders/easybuild-easyblocks/pull/2862))
        * `WRF` v4.4.1 with `foss/2022.10` ([PR #16835](https://github.com/easybuilders/easybuild-easyconfigs/pull/16835))
          * should be updated to `foss/2022b`
          * requires netCDF ([PR #16834](https://github.com/easybuilders/easybuild-easyconfigs/pull/16834))
        * HDF5 1.14.0 ([PR #17093](https://github.com/easybuilders/easybuild-easyconfigs/pull/17093) + [PR #17107](https://github.com/easybuilders/easybuild-easyconfigs/pull/17107) vs [PR #16834](https://github.com/easybuilders/easybuild-easyconfigs/pull/16834))
            * stick to HDF5 1.12.x for 2022b generation, or use latest HDF5 1.14.0?
            * HDF5 supports building in "compatibility mode" for software that is not compatible yet with HDF5 1.14.x
      * changes
        * ...

### Q&A

* 