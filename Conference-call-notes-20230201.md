(back to [[Conference calls]])

Notes on the **215th** EasyBuild conference call, Wednesday 1 February 2023 (09:00 UTC)

#### Attendees

List of attendees (XXX):

* Kenneth Hoste (HPC-UGent)
* Simon Branford (Univ. of Birmingham, UK)
* Adam
* Kurt
* Sébastien
* Jasper
* Jakub Kropacek (IT4Innovations)
* Jure
* Alex
* Mikael
* Åke

* Sebastian Achilles (JSC, Germany)
* Jasper Grimm (University of York, UK)
* Alexander Grund (TU Dresden, Germany)
* Adam Huffman (Big Data Institute, Oxford, UK)
* Kurt Lust (UAntwerpen & LUST)
* Sebastien Moretti (SIB, Switzerland)
* Mikael Öhman (Chalmers University of Technology, Sweden)
* Bart Oldeman (Digital Research Alliance of Canada)
* Jurij Pečar (EMBL, Germany) 

#### Agenda

* overview of recent developments + outlook to next EasyBuild release
* update on porting of EasyBuild docs to MarkDown (done!)
* source tarballs provided by GitHub will change
  * see https://github.blog/changelog/2023-01-30-git-archive-checksums-may-change/ + https://github.com/orgs/community/discussions/45830
* Q&A

### Recent developments

* release timeline
  * latest release: EasyBuild v4.7.0 (9 Jan 2023)
  * ETA next release (EasyBuild v4.7.1): mid Feb'23
* recent changes
    * **framework**
      * *bug fixes*
        * fix use of locate in check_os_dependency ([PR #4166](https://github.com/easybuilders/easybuild-framework/pull/4166))
        * use better test assertions by replacing use of `assertFalse`/`assertTrue` ([PR #4170](https://github.com/easybuilders/easybuild-framework/pull/4170))
        * avoid GC3Pie deprecation warning ([PR #4185](https://github.com/easybuilders/easybuild-framework/pull/4185))
        * correctly restore `sys.path` in tests ([PR #4186](https://github.com/easybuilders/easybuild-framework/pull/4186))
        * suppress output of `--skip-test-step` test ([PR #4187](https://github.com/easybuilders/easybuild-framework/pull/4187))
        * fix flaky `test_search_file` due to accidental matches for .*C++ search pattern ([PR #4190](https://github.com/easybuilders/easybuild-framework/pull/4190))
        * print warning when non-existing `start_dir` is specified for extension ([PR #4201](https://github.com/easybuilders/easybuild-framework/pull/4201))
      * *enhancements*
        * add testinstall custom easyconfig parameter to PythonPackage easyblock ([PR #2872](https://github.com/easybuilders/easybuild-easyblocks/pull/2872))
        * enforce absolute paths as start dir of extensions ([PR #4196](https://github.com/easybuilders/easybuild-framework/pull/4196))
      * *changes*
        * ...
      * *docs*
        * ...
    * **easyblocks**
      * *bug fixes*
        * check that `sanity_check_module_loaded` attribute exists before querying it in `PythonPackage` easyblock ([PR #2865](https://github.com/easybuilders/easybuild-easyblocks/pull/2865))
        * fix checking of CUDA/ROCR-Runtime dependencies for Clang to determine default build targets ([PR #2873](https://github.com/easybuilders/easybuild-easyblocks/pull/2873))
      * *enhancements*
        * make NAMD easyblock aware of (pre)testopts ([PR #2856](https://github.com/easybuilders/easybuild-easyblocks/pull/2856))
      * *updates*
        * ...
      * *changes*
        * use start dir of extension to install R packages ([PR #2867](https://github.com/easybuilders/easybuild-easyblocks/pull/2867))
          * required because of [framework PR #4196](https://github.com/easybuilders/easybuild-framework/pull/4196)
      * new software
        * ...
    * **easyconfigs**
      * *~75 easyconfig PRs were merged since last conf call*
      * *bug fixes*
        * add patches for Qt5 5.15.5 to fix compilation failures in abseil and breakpad with glibc 2.34 ([PR #17165](https://github.com/easybuilders/easybuild-easyconfigs/pull/17165))
        * add patch to make ncbi-vdb 3.0.0 compatible with HDF5 1.12.2 ([PR #17140](https://github.com/easybuilders/easybuild-easyconfigs/pull/17140))
        * add patches for Qt5 5.15.5 to fix compilation failures in abseil and breakpad with glibc 2.34 ([PR #17165](https://github.com/easybuilders/easybuild-easyconfigs/pull/17165))
        * fix typo in PMIx-4.1.0 for EBROOTLIBFABRIC ([PR #17204](https://github.com/easybuilders/easybuild-easyconfigs/pull/17204))
        * remove dependency on Pillow from scikit-bio v0.5.7 ([PR #17178](https://github.com/easybuilders/easybuild-easyconfigs/pull/17178))
      * *enhancements*
        * add sanity check command to OpenMolcas v22.10 ([PR #17128](https://github.com/easybuilders/easybuild-easyconfigs/pull/17128))
        * add `Set::Object` and `Heap::Fibonacci` extensions to Perl 5.32.1 ([PR #17151](https://github.com/easybuilders/easybuild-easyconfigs/pull/17151))
        * add additional extensions to Python 3.10.8 (required for scipy test suite) ([PR #17159](https://github.com/easybuilders/easybuild-easyconfigs/pull/17159))
        * add SDL2 dependency for FFmpeg 5.0.1 to build ffplay ([PR #17213](https://github.com/easybuilders/easybuild-easyconfigs/pull/17213))
        * enhance OpenFold 1.0.1 for standalone usage ([PR #17206](https://github.com/easybuilders/easybuild-easyconfigs/pull/17206))
      * *(noteworthy) new software*
        * finder ([PR #16910](https://github.com/easybuilders/easybuild-easyconfigs/pull/16910))
        * dorado ([PR #17195](https://github.com/easybuilders/easybuild-easyconfigs/pull/17195))
      * *noteworthy software updates*
        * PySCF 2.1.1 ([PR #16862](https://github.com/easybuilders/easybuild-easyconfigs/pull/16862))
        * `iomkl/2021b` ([PR #17147](https://github.com/easybuilders/easybuild-easyconfigs/pull/17147))
        * `intel/2022.12` ([PR #17176](https://github.com/easybuilders/easybuild-easyconfigs/pull/17176))
      * changes
        * use proper source tarball instead of cloning GitHub repository for wxWidgets v3.2.1 ([PR #17167](https://github.com/easybuilders/easybuild-easyconfigs/pull/17167))
        * stick to older PyQt-builder in easyconfig for PyQt5 5.15.5, so that 'pip check' passes ([PR #16703](https://github.com/easybuilders/easybuild-easyconfigs/pull/16703))
        * HDF5 has a FORTRAN api so must be at compiler level ([PR #17221](https://github.com/easybuilders/easybuild-easyconfigs/pull/17221))
          * should we add a check in EasyBuild framework that produces a warning (or opt-in installation failure) if `.mod` files are being found in the installation directory and `GCCcore`;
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

### Update on porting of EasyBuild docs to MarkDown

* revamped EasyBuild documentation now available at https://docs.easybuild.io
* automatic redirects are in place, there should be no broken links (`docs.easybuild.io/en/latest/...` and `easybuild.readthedocs.io/...`)

### Source tarballs provided by GitHub will change 

* see (old and re-opened) [easyconfigs issue #5151](https://github.com/easybuilders/easybuild-easyconfigs/issues/5151)
* see also https://github.blog/changelog/2023-01-30-git-archive-checksums-may-change/ + https://github.com/orgs/community/discussions/45830
* workaround could be to start using NAR hashes: a checksum on the *contents* of the source tarball (see [framework issue #4200](https://github.com/easybuilders/easybuild-framework/issues/4200))
  * big caveat here: we would need to unpack tarballs in order to compute checksum, which implies being vulnerable to zip bombs, etc.
  * so doesn't seem like a good idea
  * this also requires 
* only other option is to add alternative SHA256 checksums for (generated) source tarballs we download from GitHub...

### Q&A

* Mikael: UCC 1.1.0 (used as dep for OpenMPI in 4.1.4 in foss/2022b) is not compatible with CUDA 12
   * can we patch UCC 1.1.0 in UCC-CUDA to make it compatible with CUDA 12?
    * maybe with https://github.com/openucx/ucc/pull/700 ?
   * other option is in-place update of UCC in OpenMPI 4.1.4
    * but there's no new UCC release yet (expected April 2023)