(back to [[Conference calls]])

Notes on the **179th** EasyBuild conference call, Wednesday Aug 18th 2021 (15:00 UTC)

#### Attendees

Alphabetical list of attendees (13):

* Sebastian Achilles (Jülich Supercomputing Centre, Germany)
* Simon Branford (Univ. of Birmingham, UK)
* John Dey (Fred Hutch, Seattle, US)
* Alex Domingo (VUB, Belgium)
* Fotis Georgatos (SDSC, Switzerland)
* Jose Sergio Hleap (SHARCNET, Canada)
* Victor Holanda Rusu (CSCS, Switzerland)
* Kenneth Hoste (HPC-UGent, Belgium)
* Adam Huffman (Big Data Institute, Oxford, UK)
* Mikael Öhman (Chalmers University of Technology, Sweden)
* Åke Sandgren (Umeå University, Sweden)
* Jörg Saßmannshausen (NIHR Biomedical Research Centre, UK)
* Davide Vanzo (Microsoft Azure)










#### Agenda

* overview of recent developments
* update on support for installing AlphaFold
* 2021b common toolchains
* Q&A

### Recent developments

* release timeline
  * last release: EasyBuild v4.4.1 (July 6th)
  * ETA next release: by end of August (?)
* recent changes
    * **framework**
      * *bug fixes*
        * fix verify_imports by deleting all imported modules before re-importing them one by one ([PR #3780](https://github.com/easybuilders/easybuild-framework/pull/3780))
          * fixes bug when including multiple easyblocks and running `eb` on top of Python 2
        * don't add directory that doesn't include any files to `$PATH` or `$LD_LIBRARY_PATH` ([PR #3769](https://github.com/easybuilders/easybuild-framework/pull/3769))
        * don't parse patch files as easyconfigs when searching for where patch file is used ([PR #3786](https://github.com/easybuilders/easybuild-framework/pull/3786))
      * *enhancements*
        * also define `$BLAS_SHARED_LIBS` & co in build environment (analogous to `$BLAS_STATIC_LIBS`) ([PR #3800](https://github.com/easybuilders/easybuild-framework/pull/3800))
          * required for fixing installing of GROMACS with `foss/2021a` (due to FlexiBLAS), see [easyblocks issue #2521](https://github.com/easybuilders/easybuild-easyblocks/issues/2521)
          * Victor: what about Cray toolchains?
        * report use of `--ignore-test-failure` in success message in output ([PR #3806](https://github.com/easybuilders/easybuild-framework/pull/3806))
        * add `--filter-ecs` options to filter out easyconfigs from set of easyconfigs to install ([PR #3796](https://github.com/easybuilders/easybuild-framework/pull/3796))
      * *changes*
        * create libtinfo symlinks in easyconfigs for ncurses 6.2 (PR [#13660](https://github.com/easybuilders/easybuild-easyconfigs/pull/13660) + [#13661](https://github.com/easybuilders/easybuild-easyconfigs/pull/13661))
    * **easyblocks**
      * *bug fixes*
        * set `$I_MPI_ROOT` correctly for 2021.x in impi easyblock ([PR #2537](https://github.com/easybuilders/easybuild-easyblocks/pull/2537))
          * only requires `eb --module-only` to fix installed `impi/2021.*` modules
      * *enhancements*
        * add support for imkl 2021.x to various easyblocks ([issue #2526](https://github.com/easybuilders/easybuild-easyblocks/issues/2526))
          * Amber ([PR #2527](https://github.com/easybuilders/easybuild-easyblocks/pull/2527)), BerkeleyGW ([PR #2528](https://github.com/easybuilders/easybuild-easyblocks/pull/2528)), CP2K ([PR #2529](https://github.com/easybuilders/easybuild-easyblocks/pull/2529)), FreeFEM ([PR #2530](https://github.com/easybuilders/easybuild-easyblocks/pull/2530)), GROMACS ([PR #2531](https://github.com/easybuilders/easybuild-easyblocks/pull/2531)), numexpr ([PR #2532](https://github.com/easybuilders/easybuild-easyblocks/pull/2532))
        * let `Bundle` easyblock pick up custom easyblock for components based on name if no easyblock is specified explicitly (PRs [#2543](https://github.com/easybuilders/easybuild-easyblocks/pull/2543) + [#2547](https://github.com/easybuilders/easybuild-easyblocks/pull/2547))
      * new easyblocks
        * ORCA ([PR #2504](https://github.com/easybuilders/easybuild-easyblocks/pull/2504))
      * *changes*
        * *(none)*
    * **easyconfigs**
      * **~150 easyconfig PRs merged since last conf call!**
      * *bug fixes*
        * add upstream patch for GCC 9.x, 10.x, 11.x to avoid spurious FPE on avx512 (affects UCX) ([PR #13628](https://github.com/easybuilders/easybuild-easyconfigs/pull/13628))
        * enable EGL in recent libepoxy easyconfigs ([PR #13684](https://github.com/easybuilders/easybuild-easyconfigs/pull/13684))
      * *enhancements*
        * *(nothing major)*
      * *new software*
        * easyconfigs for over 20 new software tools, incl. `jax`, `DistributedStream`, `CellRank`, `GOATOOLS`, ...
      * *noteworthy software updates*
        * ~100 PRs with software updates...
        * lots of easyconfigs with updated software versions using `GCCcore/11.2.0` toolchain (prep for `2021b` generation of easyconfigs)
* to merge/fix/tackle soon
    * **framework**
      * *reported bugs / bug fixes*
        * make logdir writable also when `--stop`/`--fetch` is given ([PR #3771](https://github.com/easybuilders/easybuild-framework/pull/3771))
        * add optimal optimization flags for Intel compilers on AMD CPUs ([PR #3793](https://github.com/easybuilders/easybuild-framework/issues/3793))
          * `-xHost` results in only using SSE2 on AMD systems...
        * make sure git clone with a tag argument actually downloads a tag ([PR #3795](https://github.com/easybuilders/easybuild-framework/pull/3795))
        * correctly resolve templates for patches in extensions when uploading to GitHub ([PR #3805](https://github.com/easybuilders/easybuild-framework/pull/3805))
      * *enhancements*
        * avoid using a priority in `prepend_module_path` (Lmod) to avoid costly module calls ([PR #3636](https://github.com/easybuilders/easybuild-framework/pull/3636))
        * add support for installing extensions in parallel **(WIP)** ([PR #3667](https://github.com/easybuilders/easybuild-framework/pull/3667))
          * needs more test + a dedicated unit test
          * should be marked experimental at first?
        * finding modules with multiple modulepaths and HMNS ([issue #3703](https://github.com/easybuilders/easybuild-framework/issues/3703))
        * check for recursive symlinks by default before copying a folder  ([PR #3784](https://github.com/easybuilders/easybuild-framework/pull/3784))
        * add `easybuild.tools.LooseVersion` ([PR #3794](https://github.com/easybuilders/easybuild-framework/pull/3794))
          * required because `distutils` which provides `LooseVersion` will be removed in Python 3.10+ ...
        * allow optarch values to be partial maps including vector extensions ([PR #3797](https://github.com/easybuilders/easybuild-framework/pull/3797))
      * *changes*
        * fully drop support code for Python < 2.7 ([PR #3788](https://github.com/easybuilders/easybuild-framework/pull/3788))
        * test suite improvements ([PR #3790](https://github.com/easybuilders/easybuild-framework/pull/3790))
        * performance improvements of tests ([PR #3802](https://github.com/easybuilders/easybuild-framework/pull/3802))
    * **easyblocks**
      * *reported bugs / bug fixes*
        * explicitly use only OpenBLAS for PyTorch if MKL is not used ([PR #2448](https://github.com/easybuilders/easybuild-easyblocks/pull/2448))
        * clean up installation of Tkinter ([PR #2509](https://github.com/easybuilders/easybuild-easyblocks/pull/2509))
        * reset `runtest` in `CMakePythonPackage` [PR #2536](https://github.com/easybuilders/easybuild-easyblocks/pull/2536)
        * fix motorBike test in sanity check for OpenFOAM 9 ([PR 2544#](https://github.com/easybuilders/easybuild-easyblocks/pull/2544))
      * *enhancements*
        * enhance test and install step of `CMakePythonPackage` easyblock ([PR #2318](https://github.com/easybuilders/easybuild-easyblocks/pull/2318))
        * add support for installing R extensions in parallel (WIP) ([PR #2408](https://github.com/easybuilders/easybuild-easyblocks/pull/2408))
        * enable make check and sanity check exec for OpenMPI ([PR #2444](https://github.com/easybuilders/easybuild-easyblocks/pull/2444))
        * OpenSSL-1.1.eb does not install corresponding pkg-config file ([PR #2525](https://github.com/easybuilders/easybuild-easyblocks/issues/2525))
      * *changes*
        * *(nothing major)*
      * *new software*
        * custom easyblocks for:
           * RepeatModeler ([PR #2470](https://github.com/easybuilders/easybuild-easyblocks/pull/2470))
           * CRISPR-DAV ([PR #2487](https://github.com/easybuilders/easybuild-easyblocks/pull/2487))
           * jaxlib ([PR #2545](https://github.com/easybuilders/easybuild-easyblocks/pull/2545))
           * Darshan ([PR #2548](https://github.com/easybuilders/easybuild-easyblocks/pull/2548))
    * **easyconfigs**
      * *bug fixes*
        * patch to fix building Qt5.10.1 against newer glibc ([PR #13730](https://github.com/easybuilders/easybuild-easyconfigs/pull/13730))
        * pkg-config build dependency for Rust ([PR #13538](https://github.com/easybuilders/easybuild-easyconfigs/pull/13538))
          * blocked by missing `*.pc` file for OpenSSL wrapper ([easyblocks issue #2525](https://github.com/easybuilders/easybuild-easyblocks/issues/2525))
      * *enhancements*
        * ...
      * *new software*
        * AlphaFold ([PR #13744](https://github.com/easybuilders/easybuild-easyconfigs/pull/13744))
        * GIMP ([PR #13216](https://github.com/easybuilders/easybuild-easyconfigs/pull/13216))
        * pangolin (PRs [#13119](https://github.com/easybuilders/easybuild-easyconfigs/pull/13119), [#13681](https://github.com/easybuilders/easybuild-easyconfigs/pull/13681), [#13733](https://github.com/easybuilders/easybuild-easyconfigs/pull/13733))
        * UShER (PRs [#13694](https://github.com/easybuilders/easybuild-easyconfigs/pull/13694), [#13708](https://github.com/easybuilders/easybuild-easyconfigs/pull/13708))
      * *software updates*
        * SciPy-bundle with `intel/2021a` ([PR #12964](https://github.com/easybuilders/easybuild-easyconfigs/pull/12964))
          * need to look into handful of failing tests...

### Common toolchains

#### 2021b (WIP!)

* base: `GCCcore/11.2.0`
  * what about compatibility with Intel compilers?
* merged easyconfigs PRs with `GCCcore/11.2.0`:
  * OpenBLAS 0.3.17: [#13580](https://github.com/easybuilders/easybuild-easyconfigs/pull/13580) + [#13625](https://github.com/easybuilders/easybuild-easyconfigs/pull/13625)
  * Perl 5.34.0: [#13573](https://github.com/easybuilders/easybuild-easyconfigs/pull/13573)
  * Python 3.9.6: [#13633](https://github.com/easybuilders/easybuild-easyconfigs/pull/13633)
  * UCX + UCX-CUDA 1.11.0: [#13634](https://github.com/easybuilders/easybuild-easyconfigs/pull/13634) + [#13667](https://github.com/easybuilders/easybuild-easyconfigs/pull/13667)
  * + ~50 other PRs
* easyconfig for OpenMPI 4.1.1 with `GCCcore/11.2.0` ([#13668](https://github.com/easybuilders/easybuild-easyconfigs/pull/13668))
   * same OpenMPI as in `foss/2021a`
   * should we wait until OpenMPI 4.1.2 is released?
   * is OpenMPI 4.1.1 actually compatible with PMIx 4.x?
   * `foss/2021b` is important for GPU software (GCC 11.2 is officially supported in latest CUDA) 
* PR for `intel/2021.07` (candidate for `intel/2021b`): [#13639](https://github.com/easybuilders/easybuild-easyconfigs/pull/13639)
  * unofficially, latest Intel versions should be compatible with GCC 11.2 ...

### AlphaFold

- WIP PR for AlphaFold easyconfig (foss/2020b): [#13744](https://github.com/easybuilders/easybuild-easyconfigs/pull/13744)
  * but AlphaFold doesn't seem well suited to be run CPU-only...
    - 15x speedup when running on P100 GPU (for the `small_bfd` dataset)
    - `bfd` vs `small_bfd` is 100x in data volume (~1.7TB vs 17GB)
  * easyconfig for required `aria2` dependency merged via [PR #13709](https://github.com/easybuilders/easybuild-easyconfigs/pull/13709)
  * easyconfig for required `jax` dependency merged via [PR #13622](https://github.com/easybuilders/easybuild-easyconfigs/pull/13622)

- custom easyblock for `jaxlib` (component in `jax` installation): https://github.com/easybuilders/easybuild-easyblocks/pull/2545
  * required because: uses Bazel as build tool, additional options/work needed when building with CUDA support enabled
  * corresponding (updated) `jax` easyconfigs (`foss/2020b` + `fosscuda/2020b`): https://github.com/easybuilders/easybuild-easyconfigs/pull/13760
    * still some trouble with the test suite
    * several tests fail, even when setting various magic environment variables to steer the tests
      * patch out the broken tests
    * trouble in multi-GPU context
    * severely overloading cores when running tests in parallel (even close to a fork bomb...)
  

### Q&A

* Mikael: no more releases of Qt 5.15.x
  * we should start looking into Qt6 soon-ish
  * latest bugfix releases of 5.15.x are not public...
* Mikael: should we start having GTK2 and GTK3?
  * they seem to be compatible to have both active at the same time
* Fotis: who was looking into GitLab integration for testing EasyBuild?
  * to enable use of `--new-pr` to a GitLab repository
  * it's possible to combine GitLab CI/CD to test GitHub repositories