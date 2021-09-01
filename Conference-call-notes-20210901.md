(back to [[Conference calls]])

Notes on the **180th** EasyBuild conference call, Wednesday Aug Sept 1st 2021 (15:00 UTC)

#### Attendees

Alphabetical list of attendees (7):

* Simon Branford (Univ. of Birmingham, UK)
* Alexander Grund (TU Dresden, Germany
* Kenneth Hoste (HPC-UGent, Belgium)
* Adam Huffman (Big Data Institute, Oxford, UK)
* Terje Kvernes (University of Oslo, Norway)
* Sam Moors (Vrije Universiteit Brussel, Belgium)
* Jörg Saßmannshausen (NIHR Biomedical Research Centre, UK)


#### Agenda

* overview of recent developments
* Q&A

### Recent developments

* release timeline
  * last release: EasyBuild v4.4.1 (July 6th)
  * ETA next release: ASAP
  * over 400 merged easyconfig PRs since last release...
  * TODO
    * clean up 4.4.2 milestones, move stuff to "release after 4.4.2" milestone
    * merge last couple of (bug fix) PRs
    * regression test 
* recent changes
    * **framework**
      * *bug fixes*
        * make logdir writable also when `--stop`/`--fetch` is given ([PR #3771](https://github.com/easybuilders/easybuild-framework/pull/3771))
        * check for recursive symlinks by default before copying a folder  ([PR #3784](https://github.com/easybuilders/easybuild-framework/pull/3784))
      * *enhancements*
        * speed up `set_parallel` method in EasyBlock class ([PR #3812](https://github.com/easybuilders/easybuild-framework/pull/3812))
        * add `get_cuda_cc_template_value` method to EasyConfig class ([PR #3807](https://github.com/easybuilders/easybuild-framework/pull/3807))
      * *changes*
        * add per-extension timing in output produced by `eb` command ([PR #3734](https://github.com/easybuilders/easybuild-framework/pull/3734))
        * speed up tests by caching checked paths in `set_tmpdir` + less test cases for `test_compiler_dependent_optarch` ([PR #3802](https://github.com/easybuilders/easybuild-framework/pull/3802))
    * **easyblocks**
      * *bug fixes*
        * copy the list to avoid changing the original lists in `DEFAULT_TARGETS_MAP` for Clang and LLVM ([PR #2556](https://github.com/easybuilders/easybuild-easyblocks/pull/2556))
        * fix motorBike test in sanity check for OpenFOAM 9 ([PR #254](https://github.com/easybuilders/easybuild-easyblocks/pull/2544))
        * generate and install pkg-config files for OpenSSL wrapper ([PR #2549](https://github.com/easybuilders/easybuild-easyblocks/pull/2549))
        * keep symlinks in cuDNN installations ([PR #2550](https://github.com/easybuilders/easybuild-easyblocks/pull/2550))
        * use `${BLAS,LAPACK}_SHARED_LIBS` in GROMACS easyblock for FlexiBLAS-based toolchains ([PR #2552](https://github.com/easybuilders/easybuild-easyblocks/pull/2552))
      * *enhancements*
        * update ABAQUS easyblock to support installation of v2020 ([PR #2034](https://github.com/easybuilders/easybuild-easyblocks/pull/2034))
        * don't run "setup.py config" for numpy >= 1.21, since it's no longer supported ([PR #2554](https://github.com/easybuilders/easybuild-easyblocks/pull/2554))
        * update WIEN2k easyblock to handle new intel versions, WIEN2k v21, Perl dependency and tuning of dimension parameters ([PR #2558](https://github.com/easybuilders/easybuild-easyblocks/pull/2558))
      * new easyblocks
         * RepeatModeler ([PR #2470](https://github.com/easybuilders/easybuild-easyblocks/pull/2470))
         * CRISPR-DAV ([PR #2487](https://github.com/easybuilders/easybuild-easyblocks/pull/2487))
         * jaxlib ([PR #2545](https://github.com/easybuilders/easybuild-easyblocks/pull/2545))
      * *changes*
        * enable make check and sanity check exec for OpenMPI ([PR #2444](https://github.com/easybuilders/easybuild-easyblocks/pull/2444))
        * simplify Boost easyblock ([PR #2513](https://github.com/easybuilders/easybuild-easyblocks/pull/2513))
    * **easyconfigs**
      * **more than 130 easyconfig PRs merged since last conf call!**
      * *bug fixes*
        * add patch to fix building Qt5 v5.10.1 against newer glibc ([PR #13730](https://github.com/easybuilders/easybuild-easyconfigs/pull/13730))
        * fix PCRE dependency for GDAL 3.2.1 and 3.3.0, don't use PCRE2 ([PR #13861](https://github.com/easybuilders/easybuild-easyconfigs/pull/13861))
        * fix sanity check error for OpenCV v4.5.1 by adding (and using) freetype and HarfBuzz dependencies ([PR #12517](https://github.com/easybuilders/easybuild-easyconfigs/pull/12517))
        * various PRs to add missing `pkg-config` build dependency (cfr. [PR #13538](https://github.com/easybuilders/easybuild-easyconfigs/pull/13538) for `Rust`)
      * *enhancements*
        * *(nothing major)*
      * *new software*
        * AlphaFold with `foss/2020b` ([PR #13744](https://github.com/easybuilders/easybuild-easyconfigs/pull/13744))
          * incl. `jax` dependency ([PR #13622](https://github.com/easybuilders/easybuild-easyconfigs/pull/13622) + [PR #13760](https://github.com/easybuilders/easybuild-easyconfigs/pull/13760))
          * to merge: AlphaFold with `fosscuda/2020b` ([PR #13867](https://github.com/easybuilders/easybuild-easyconfigs/pull/13867))
        * RepeatModeler ([PR #13126](https://github.com/easybuilders/easybuild-easyconfigs/pull/13126))
        * pangolin ([PR #13733](https://github.com/easybuilders/easybuild-easyconfigs/pull/13733)) (+ UShER [PR #13708](https://github.com/easybuilders/easybuild-easyconfigs/pull/13708))
        * GIMP ([PR #13216](https://github.com/easybuilders/easybuild-easyconfigs/pull/13216))
        * CRISPR-DAV ([PR #13139](https://github.com/easybuilders/easybuild-easyconfigs/pull/13139))
      * *noteworthy software updates*
        * more than 75 PRs with software updates...
        * lots of easyconfigs with updated software versions using `GCCcore/11.2.0` toolchain (prep for `2021b` generation of easyconfigs)
        * OpenFOAM v2106 ([PR #13266](https://github.com/easybuilders/easybuild-easyconfigs/pull/13266)) + OpenFOAM 9 ([PR #13767](https://github.com/easybuilders/easybuild-easyconfigs/pull/13767)) with `foss/2021a`
        * GROMACS 2021.03 with `foss/2021a` (FlexiBLAS) ([PR #13772](https://github.com/easybuilders/easybuild-easyconfigs/pull/13772))
* to merge/fix/tackle soon
    * **framework**
      * *reported bugs / bug fixes*
        * add optimal optimization flags for Intel compilers on AMD CPUs ([issue #3793](https://github.com/easybuilders/easybuild-framework/issues/3793))
          * `-xHost` results in only using SSE2 on AMD systems...
        * allow optarch values to be partial maps including vector extensions ([PR #3797](https://github.com/easybuilders/easybuild-framework/pull/3797)
        * make sure git clone with a tag argument actually downloads a tag ([PR #3795](https://github.com/easybuilders/easybuild-framework/pull/3795))
        * correctly resolve templates for patches in extensions when uploading to GitHub ([PR #3805](https://github.com/easybuilders/easybuild-framework/pull/3805))
      * *enhancements*
        * avoid using a priority in `prepend_module_path` (Lmod) to avoid costly module calls ([PR #3636](https://github.com/easybuilders/easybuild-framework/pull/3636))
        * add support for installing extensions in parallel **(WIP)** ([PR #3667](https://github.com/easybuilders/easybuild-framework/pull/3667))
          * needs more test + a dedicated unit test
          * should be marked experimental at first?
        * finding modules with multiple modulepaths and HMNS ([issue #3703](https://github.com/easybuilders/easybuild-framework/issues/3703))
        * add `easybuild.tools.LooseVersion` ([PR #3794](https://github.com/easybuilders/easybuild-framework/pull/3794))
          * required because `distutils` which provides `LooseVersion` will be removed in Python 3.10+ ...
      * *changes*
        * fully drop support code for Python < 2.7 ([PR #3788](https://github.com/easybuilders/easybuild-framework/pull/3788))
        * test suite improvements ([PR #3790](https://github.com/easybuilders/easybuild-framework/pull/3790))
        * use OpenBLAS directly on POWER for foss toolchain ([PR #3809](https://github.com/easybuilders/easybuild-framework/pull/3809))
           * see also [easyconfigs PR #13836](https://github.com/easybuilders/easybuild-easyconfigs/pull/13836)
           * required because of segfault in FlexiBLAS on POWER, due to bug in GCC; see [issue #12968](https://github.com/easybuilders/easybuild-easyconfigs/issues/12968)
    * **easyblocks**
      * *reported bugs / bug fixes*
        * *(nothing major?)*
      * *enhancements*
        * *(nothing major?)*
        * add support for installing R extensions in parallel (WIP) ([PR #2408](https://github.com/easybuilders/easybuild-easyblocks/pull/2408))
      * *changes*
        * *(nothing major?)*
      * *new software*
        * *(nothing major?)*
    * **easyconfigs**
      * *bug reports & fixes*
        * cuDNN version mismatch for TensorFlow 2.5.0 ([issue #13796](https://github.com/easybuilders/easybuild-easyconfigs/issues/13796))
        * only set maxparallel for jax extension itself ([PR #13851](https://github.com/easybuilders/easybuild-easyconfigs/pull/13851))
          * requires https://github.com/easybuilders/easybuild-framework/pull/3811 (WIP)
        * update to libjxl 0.5 + disable building of man pages ([PR #13829](https://github.com/easybuilders/easybuild-easyconfigs/pull/13829))
        * patch reframe script to ensure Python packages are picked up from ReFrame installation directory in recent ReFrame easyconfigs ([PR #13844](https://github.com/easybuilders/easybuild-easyconfigs/pull/13844))
      * *enhancements*
        * *(nothing major?)*
      * *new software*
        * *(nothing major?)*
      * *software updates*
        * SciPy-bundle with `intel/2021a` ([PR #12964](https://github.com/easybuilders/easybuild-easyconfigs/pull/12964))
          * need to look into handful of failing tests...

### Common toolchains

#### 2021b (WIP!)

* for now: `foss/2021.07` and `intel/2021.07` (candidates for `2021b` after testing confirms they work well)
* base: `GCCcore/11.2.0`
  * ~unofficially, latest Intel versions should be compatible with GCC 11.2 ...~
  * Sebastian got word that "Intel compiler 2021.3.0 is ***not*** compatible with GCC 11.2.0"
* merged easyconfigs PRs with `GCCcore/11.2.0`:
  * OpenMPI v4.1.1: [#13668](https://github.com/easybuilders/easybuild-easyconfigs/pull/13668)
  * `foss/2021.07` ([PR #13788](https://github.com/easybuilders/easybuild-easyconfigs/pull/13788))
  * OSU-Micro-Benchmarks v5.7.1 w/ `gompi/2021.07` ([PR #13713](https://github.com/easybuilders/easybuild-easyconfigs/pull/13713))
  * HPL v2.3 + HPCG v3.1 with `foss/2021.07` ([PR #13804](https://github.com/easybuilders/easybuild-easyconfigs/pull/13804))
* TODO:
  * `intel/2021.07` ([PR #13639](https://github.com/easybuilders/easybuild-easyconfigs/pull/13639))
  * `SciPy-bundle` with `foss/2021.07` ([PR #13789](https://github.com/easybuilders/easybuild-easyconfigs/pull/13789))
    * segfault in tests on some systems?

### Q&A

* Sam: include common build dependencies like `pkg-config` with toolchain?
  * see long-standing open issue?
  * better/easier approach is probably to test in environment without `pkg-config` in OS (through containers)
* Jörg: offering help with use of containers
  * see https://github.com/sassy-crick/Singularity-Easybuild