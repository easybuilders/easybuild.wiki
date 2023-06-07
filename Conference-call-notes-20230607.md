(back to [[Conference calls]])

Notes on the **223rd** EasyBuild conference call, Wednesday 7 June 2023 (15:00 UTC)

#### Attendees

List of attendees (17):

* Sebastian Achilles (JSC, Germany)
* Simon Branford (Univ. of Birmingham, UK)
* Alex Domingo (Vrije Universiteit Brussel, Belgium)
* Jasper Grimm (University of York, UK)
* Sven Hansen (RWTH, Germany)
* Kenneth Hoste (HPC-UGent, Belgium)
* Terje Kvernes (University of Oslo, Norway)
* Sam Moors (Vrije Universiteit Brussel, Belgium)
* Sebastien Moretti (SIB, Switzerland)
* Alan O'Cais (CECAM, Univ. of Barcelona)
* Mikael Öhman (Chalmers University of Technology, Sweden)
* Bart Oldeman (Digital Research Alliance of Canada)
* Jurij Pečar (EMBL, Germany)
* Jörg Saßmannshausen (Imperial College London, UK)
* Alexandre Strube (JSC, Germany
* Caspar van Leeuwen (SURF, Netherlands)
* Davide Vanzo (Microsoft)

#### Agenda

* overview of recent developments + outlook to next release
* progress on 2023a update of common toolchains
* Q&A

### Recent developments

* release timeline
  * latest release: EasyBuild v4.7.2 (28 May 2023)
  * ETA next release (EasyBuild v4.7.3?): end of June'23
* progress on EasyBuild 5.0
    * see updates in https://github.com/easybuilders/easybuild/wiki/EasyBuild-5.0-working-group
* recent changes
    * **docs** *(merged PRs)*
        * updates for EasyBuild v4.7.2 ([PR #160](https://github.com/easybuilders/easybuild-docs/pull/160) + [PR #161](https://github.com/easybuilders/easybuild-docs/pull/161))
        * review of controlling-compiler-optimization-flags page ([PR #162](https://github.com/easybuilders/easybuild-docs/pull/162))
        * switch markdown linter ([PR #165](https://github.com/easybuilders/easybuild-docs/pull/165))
            * slightly better, less false positives on YAML header
    * **framework** *(merged PRs)*
      * *bug fixes*
        * ...
      * *enhancements*
        * ...
      * *changes*
        * stop running tests with Python 2.7 since it is no longer supported in GitHub Actions ([PR #4267](https://github.com/easybuilders/easybuild-framework/pull/4267))
            * we could restore running tests for EasyBuild 4.x via a CentOS 7 container - see also [PR #3968](https://github.com/easybuilders/easybuild-framework/pull/3968) to ads end-to-end test for running EasyBuild in different Linux distros using containers
            * it's quite possible that support for running tests on top of Python 3.6 (EOL since Dec'21) will removed soon as well... :scream:
      * *EasyBuild 5.0* (to `5.0.x` branch)
        * ...
    * **easyblocks** *(merged PRs)*
      * *bug fixes*
        * update GCC easyblock to ensure that `--sysroot` is passed to linker (but only when it needs to be) ([PR #2921](https://github.com/easybuilders/easybuild-easyblocks/pull/2921))
        * enhance Cargo constructor to avoid processing list of crates multiple times into sources ([PR #2934](https://github.com/easybuilders/easybuild-easyblocks/pull/2934))
        * update OpenBLAS easyblock since `make shared` is necessary and sufficient with OpenBLAS 0.3.23 + recent parallel build fixes ([PR #2944](https://github.com/easybuilders/easybuild-easyblocks/pull/2944))
      * *enhancements*
        * ...
      * *updates*
        * ...
      * *changes*
        * stop running tests with Python 2.7 since it is no longer supported in GitHub Actions ([PR #2943](https://github.com/easybuilders/easybuild-easyblocks/pull/2943))
      * new software
        * ...
      * *EasyBuild 5.0* (to `5.0.x` branch)
        * ...
    * **easyconfigs** *(merged PRs)*
      * *>XXX easyconfig PRs were merged since last conf call*
      * *bug fixes*
        * add patch to fix test_quantization in PyTorch 1.12.1 ([PR #17908](https://github.com/easybuilders/easybuild-easyconfigs/pull/17908))
        * fix download of R-transport by adding archive source URL ([PR #17968](https://github.com/easybuilders/easybuild-easyconfigs/pull/17968))
        * fix exec permissions for all binaries & scripts of L_RNA_scaffolder 20190530 ([PR #18030](https://github.com/easybuilders/easybuild-easyconfigs/pull/18030))
        * fix `--sanity-check-only` for MAGeCK v0.5.9.4 ([PR #18047](https://github.com/easybuilders/easybuild-easyconfigs/pull/18047))
      * *enhancements*
        * switch bamtofastq to Cargo easyblock ([PR #17595](https://github.com/easybuilders/easybuild-easyconfigs/pull/17595))
        * update easyconfig for Longshot 0.4.5 to use Cargo easyblock ([PR #17666](https://github.com/easybuilders/easybuild-easyconfigs/pull/17666))
            * there could be an eb option for that
      * *(noteworthy) new software*
        * see also https://github.com/easybuilders/easybuild-easyconfigs/pulls?q=is%3Apr+is%3Amerged+label%3Anew
      * *noteworthy software updates*
        * see also https://github.com/easybuilders/easybuild-easyconfigs/pulls?q=is%3Apr+is%3Amerged+label%3Aupdate+
        * GCC 11.4.0 ([PR #17993](https://github.com/easybuilders/easybuild-easyconfigs/pull/17993))
      * changes
        * stick to FFmpeg 4.4.2 as dependency for SoX 14.4.2 ([PR #17998](https://github.com/easybuilders/easybuild-easyconfigs/pull/17998))
        * stop running easyconfig unit tests with Python 2.7 ([PR #18006](https://github.com/easybuilders/easybuild-easyconfigs/pull/18006))
        * update SUNDIALS dependency for Cantera v2.6.0 to v6.5.1 + add missing dependencies ([PR #18041](https://github.com/easybuilders/easybuild-easyconfigs/pull/18041))
* work in progress
    * **docs** *(open PRs + issues)*
        * project board to perform yearly review cycle of all documentation pages: https://github.com/orgs/easybuilders/projects/17/views/1
        * add page with overview of changes in EasyBuild v5.0 ([PR #137](https://github.com/easybuilders/easybuild-docs/pull/137))
        * rank down release notes page in search results ([PR #159](https://github.com/easybuilders/easybuild-docs/pull/159))
        * review of `log-files` page ([PR #163](https://github.com/easybuilders/easybuild-docs/pull/163))
        * review of `locks` page ([PR #166](https://github.com/easybuilders/easybuild-docs/pull/166))
        * Suggestion: List of common easyblocks ([issue #164](https://github.com/easybuilders/easybuild-docs/issues/164) + [issue #154](https://github.com/easybuilders/easybuild-docs/issues/154))
    * **framework** *(open PRs + issues)*
      * *reported bugs / bug fixes*
        * Python packages are being installed to `local/lib/python*/dist-packages` due to tweaks to `sysconfig.py` in OS ([issue #4128](https://github.com/easybuilders/easybuild-framework/issues/4128))
        * stop relying on `imp` (will no longer be available in Python 3.12) ([issue #4264](https://github.com/easybuilders/easybuild-framework/issues/4264))
            * `importlib` is a "drop-in" replacement
      * *enhancements*
        * change `tar` command used in `get_source_tarball_from_git` to get reproducible tarballs ([PR #4248](https://github.com/easybuilders/easybuild-framework/pull/4248))
            * considering this for EasyBuild 5.0
      * *changes*
        * use version suffixes in PR title instead of Python versions when using `--new-pr` ([PR #4253](https://github.com/easybuilders/easybuild-framework/pull/4253))
      * *EasyBuild 5.0* (to `5.0.x` branch)
        * enable `--trace` by default ([PR #4250](https://github.com/easybuilders/easybuild-framework/pull/4250))
            * significant effort needed to avoid broken tests due to extra output being generated
            * almost there: test suite passes, but there's some unexpected additional output not being captured/ignored
            * also need to verify whether GitHub tests (which are skipped in a PR) need some love
    * **easyblocks** *(open PRs + issues)*
      * bug reports/fixes
        * improve depot management in `JuliaPackage` ([PR #2935](https://github.com/easybuilders/easybuild-easyblocks/pull/2935))
            * see also [issue #17455](https://github.com/easybuilders/easybuild-easyconfigs/issues/17455)
            * Bart: should check use of `:` in `$JULIA_DEPOT_PATH`
        * add check to make sure that easyblocks that derive from `Extension` and customize `sanity_check_step` have a `return` statement ([WIP PR #2940](https://github.com/easybuilders/easybuild-easyblocks/pull/2940))
        * improve handling of `optarch` in `Cargo` easyblock ([PR #2947](https://github.com/easybuilders/easybuild-easyblocks/pull/2947))
        * fixes issue in sympy test step when tmpdir is a symlink ([PR #2949](https://github.com/easybuilders/easybuild-easyblocks/pull/2949))
      * enhancements
        * add support for NVIDIA Hopper CC 9.0 in LAMMPS ([PR #2941](https://github.com/easybuilders/easybuild-easyblocks/pull/2941))
      * *updates*
        * handle new directory structure for Intel Advisor ([PR #2942](https://github.com/easybuilders/easybuild-easyblocks/pull/2942))
      * new easyblocks
        * custom easyblock for TURBOMOLE ([PR #2930](https://github.com/easybuilders/easybuild-easyblocks/pull/2930))
        * custom easyblocks for Spparks and Stitch ([PR #2948](https://github.com/easybuilders/easybuild-easyblocks/pull/2948))
        * add `PerlBundle` generic easyblock for installing a bundle of Perl modules ([PR #2945](https://github.com/easybuilders/easybuild-easyblocks/pull/2945))
      * *changes*
        * ...
    * **easyconfigs** *(open PRs + issues)*
      * **still over 800 open easyconfig PRs...**
      * bug fixes/reports
        * set user depot `~/.julia` as top entry in `$JULIA_DEPOT_PATH` ([PR #17976](https://github.com/easybuilders/easybuild-easyconfigs/pull/17976))
        * netCDF 4.9.0 tests fail when RPATH support is enabled ([issue #17983](https://github.com/easybuilders/easybuild-easyconfigs/issues/17983))
      * enhancements
        * improve check for multi-variant dependencies per generation of easyconfigs ([PR #12687](https://github.com/easybuilders/easybuild-easyconfigs/pull/12687))
      * *new software*
        * see https://github.com/easybuilders/easybuild-easyconfigs/labels/new
      * *noteworthy software updates*
        * AlphaPulldown ([PR #17774](https://github.com/easybuilders/easybuild-easyconfigs/pull/17774))
        * CP2K v9.1 & v2022.1 for foss 2022a ([PR #16007](https://github.com/easybuilders/easybuild-easyconfigs/pull/16007))
        * PyTorch 1.13.1 ([PR #17155](https://github.com/easybuilders/easybuild-easyconfigs/pull/17155) + [PR #17156](https://github.com/easybuilders/easybuild-easyconfigs/pull/17156))
      * changes
        * ...

### 2023a update of common toolchains

* see [PRs marked with `2023a` label](https://github.com/easybuilders/easybuild-easyconfigs/labels/2023a)
* using GCC 12.3.0 as a base
* see https://github.com/easybuilders/easybuild-easyconfigs/labels/2023a
* Perl 5.36.1 with minimal set of extensions in [merged PR #17946](https://github.com/easybuilders/easybuild-easyconfigs/pull/17946)
    * `Perl-bundle-CPAN` easyconfig ([PR #17970](https://github.com/easybuilders/easybuild-easyconfigs/pull/17970))
* Python 3.11.3 with minimal set of extensions in [merged PR #17955](https://github.com/easybuilders/easybuild-easyconfigs/pull/17955)
  * only included `setuptools` + `pip` + `wheel` as extensions
  * TODO:
      * `Python-bundle-PyPI` easyconfig for other extensions
      * separate easyconfig for `virtualenv`
      * figure out what to do with build tools like `poetry`, `hatchling`, etc.: separate easyconfig or include in `Python-bundle-PyPI`
* next PRs:
    * OpenBLAS ([PR #18012](https://github.com/easybuilders/easybuild-easyconfigs/pull/18012))
    * Rust ([PR #18016](https://github.com/easybuilders/easybuild-easyconfigs/pull/18016))
* see also notes in https://github.com/easybuilders/easybuild/wiki/EasyBuild-5.0-working-group + https://hackmd.io/K1QhWGfdQWa2ZtlXlWVCCA
* we'll stay away from OpenMPI 5.0 for foss/2023a, and go with latest OpenMPI 4.x
* PMIx v4.2.4 release is close (?)
    * see https://github.com/openpmix/openpmix/issues/2983
* UCC 1.1.2 release should be out soon
* problem for candidate for intel/2023a
    * intel-compilers 2023.1 depends on GCCcore/12.2.0
* Simon: testing has mostly been done on RHEL8-derivatives
    * should also test on Ubuntu, CentOS 7, etc.
* CUDA version for 2023a?
    * CUDA 12.1 should be compatible with GCC 12.x, so OK
    * support for sm35 (K40) + sm37 (K80) are being dropped

### Q&A

* Jörg: configure problem with OpenMPI 4.1.4 on system with PBSPro
    * done via a hook
        * pre-configure
            * `self.cfg['configopts'] = self.cfg['configopts'] + '--with-tm=/opt/pbs --enable-ipv6 '`
        * pre-prepare
            * `self.cfg['preconfigopts'] = self.cfg['preconfigopts'] + 'LIBS="/lib64/libcrypto.so.1.1.1k $LIBS "'`
                * can pbs be asked how to link to it (via `pkg-config`?)
                * should try with `-lpbs -lcrypto`?
                * shouldn't be linking to `.so.1.1.1k`, but `.so`
    * libpbs is pulling in the OpenSSL dependency
    * including `OpenSSL/1.1` as a dependency for OpenMPI *could* help, because it will affect which paths are considered by `pkg-config`
    * should also test OpenMPI v4.1.5 - https://github.com/easybuilders/easybuild-easyconfigs/pull/18053
* Jurij: Any plans for ROCm?
    * Mikael: setup done for UCC/UCX should also be applicable to ROCm
    * see work done by JSC + LUMI
    * Sebastian: easyconfig for ROCm for source => https://github.com/easybuilders/JSC/blob/2022/Overlays/jureca_mi200_overlay/r/ROCm/ROCm-5.4.0-gobliflaf-11.2.0-3.2.eb