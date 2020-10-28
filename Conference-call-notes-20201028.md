(back to [[Conference calls]])

Notes on the **159th** EasyBuild conference call, Wednesday October 28th 2020 (09:00 UTC - 10:00 CET)

#### Attendees

Alphabetical list of attendees (XXX):

* Kenneth Hoste (HPC-UGent, Belgium)
* Simon
* Jörg
* Alan
* Mikael
* Adam


* Simon Branford (Univ. of Birmingham, UK)
* Terje Kvernes (University of Oslo, Norway)
* Adam Huffman (Big Data Institute, Oxford, UK)
* Alan O'Cais (Jülich Supercomputing Centre, Germany)
* Mikael Öhman (Chalmers University of Technology, Sweden) 
* Åke Sandgren (Umeå University, Sweden)
* Jörg Saßmannshausen (NIHR Biomedical Research Centre, UK)
* Joachim Hein (Lunarc, Lund University, Sweden) 
* Caspar van Leeuwen (SURF.nl)
* Lars Viklund (Umeå University, Sweden)


#### Agenda

* recent developments
* updates on 2020b version of common toolchains (foss, intel)
* Q&A

### Recent developments

* ETA for EasyBuild v4.3.1 release: **tomorrow** (Oct 29th 2020)
  * `4.3.x` branches are ready to make the release
  * PRs that are merged in `develop` branches from this point forward will not be included in EaysBuild v4.3.1 release!
* recent changes
    * **framework**
      * *bug fixes*
        * avoid confusing error log message when determining `impi` version while trying to define value for `%(mpi_cmd_prefix)s` template ([PR #3474](https://github.com/easybuilders/easybuild-framework/pull/3474))
        * unset `$LD_LIBRARY_PATH` when checking for OS dependencies with '`rpm`' & co ([PR #3477](https://github.com/easybuilders/easybuild-framework/pull/3477))
          * fixes failing OS dependency check because `rpm` command is broken when `XZ` module is loaded as dependency...
        * take `source_urls`, `checksums`, `patches` into account when extension source is specified via '`sources`' (([PR #3487](https://github.com/easybuilders/easybuild-framework/pull/3487))
        * don't change directory in `download_repo` function in `tools.github` ([PR #3486](https://github.com/easybuilders/easybuild-framework/pull/3486))
      * *enhancements*
        * check for `_VERSION` and `_PREFIX` Cray environment variables with both software and module name ([PR #3460](https://github.com/easybuilders/easybuild-framework/pull/3460))
        * allow including easyblocks from multiple PRs (([PR #3480](https://github.com/easybuilders/easybuild-framework/pull/3480) + [PR #3481](https://github.com/easybuilders/easybuild-framework/pull/3481))
    * **easyblocks**
      * *bug fixes*
        * respect `--disable-mpi-tests` in Siesta easyblock ([PR #2207](https://github.com/easybuilders/easybuild-easyblocks/pull/2207))
      * *enhancements*
        * add easyblock for CFDEMcoupling ([PR #1439](https://github.com/easybuilders/easybuild-easyblocks/pull/1439))
        * custom easyblock for NVHPC ([PR #2190](https://github.com/easybuilders/easybuild-easyblocks/pull/2190))
        * add support to RubyGem easyblock for installing zipped gems ([PR #2203](https://github.com/easybuilders/easybuild-easyblocks/pull/2203))
        * update ScaLAPACK easyblock to support installation with CMake for recent versions (>= v2.1.0) ([PR #2205](https://github.com/easybuilders/easybuild-easyblocks/pull/2205))
        * only enable CUDA in LAMMPS if it is an explicit dep + add support for building for NVIDIA Ampere GPUs ([PR #2208](https://github.com/easybuilders/easybuild-easyblocks/pull/2208))
        * update Score-P easyblock to add support for NVHPC toolchain ([PR #2206](https://github.com/easybuilders/easybuild-easyblocks/pull/2206)
    * **easyconfigs**
      * ~100 *merged* easyconfig PRs in last 2 weeks!
      * *bug fixes*
        * add patch for OpenMPI 3.1.4 (`foss/2019b`) adding device parameters for ConnectX-6 ([PR #11575](https://github.com/easybuilders/easybuild-easyconfigs/pull/11575))
      * *enhancements*
        * update `Java/1.8` wrapper to also support `aarch64` ([PR #11545](https://github.com/easybuilders/easybuild-easyconfigs/pull/11545))
      * *new software*
        * CFDEMCoupling ([PR #6465](https://github.com/easybuilders/easybuild-easyconfigs/pull/6465))
      * *software updates*
        * Bazel 3.6.0 w/ `GCCcore/9.3.0` ([PR #11543](https://github.com/easybuilders/easybuild-easyconfigs/pull/11543))
        * TensorFlow v2.3.1 with `foss/2020a` ([PR #11546](https://github.com/easybuilders/easybuild-easyconfigs/pull/11546))
        * ReFrame v3.2 ([PR #11554](https://github.com/easybuilders/easybuild-easyconfigs/pull/11554))
      * *changes*
        * Rename `jupyterhub` to `JupyterHub` ([PR #11558](https://github.com/easybuilders/easybuild-easyconfigs/pull/11558) + [PR #11571](https://github.com/easybuilders/easybuild-easyconfigs/pull/11571))
* to merge soon (won't be included in EasyBuild v4.3.1 anymore!)
    * **framework** ([v4.3.2 milestone](https://github.com/easybuilders/easybuild-framework/milestone/82))
      * *bug fixes*
        * fix combination of `--copy-eb` and `--from-pr` (PRs [#3473](https://github.com/easybuilders/easybuild-framework/pull/3473) + [#3482](https://github.com/easybuilders/easybuild-framework/pull/3482))
          * and related PRs [#3483](https://github.com/easybuilders/easybuild-framework/pull/3483), [#3484](https://github.com/easybuilders/easybuild-framework/pull/3484), [#3485](https://github.com/easybuilders/easybuild-framework/pull/3485)
      * *enhancements*
        * enhance `apply_regex_substitutions` to allow specifying action to take in case there are no matches ([PR #3440](https://github.com/easybuilders/easybuild-framework/pull/3440))
        * add support for using customized HTTP headers in `download_file` ([PR #3472](https://github.com/easybuilders/easybuild-framework/pull/3472))
    * **easyblocks** ([v4.3.2 milestone](https://github.com/easybuilders/easybuild-easyblocks/milestone/69))
      * *enhancements*
        * enhance OpenBLAS easyblock to make it aware of `optarch` ([PR #1946](https://github.com/easybuilders/easybuild-easyblocks/pull/1946))
        * improve config checks for Boost.MPI and Boost.Python and fix sanity checks of MT libs ([PR #2167](https://github.com/easybuilders/easybuild-easyblocks/pull/2167))
          * didn't get merged for EasBuild v4.3.1 because it broke the installation of some existing `Boost` easyconfigs...
        * run `motorBike` tutorial case for recent (community) OpenFOAM versions ([PR #2201](https://github.com/easybuilders/easybuild-easyblocks/pull/2201))
    * **easyconfigs** ([v4.3.2 milestone](https://github.com/easybuilders/easybuild-easyconfigs/milestone/74))
      * *bug fixes*
        * added missing space in `configopts` in ParaView 5.8.0 easyconfigs using 2020a toolchain ([PR #10989](https://github.com/easybuilders/easybuild-easyconfigs/pull/10989))
          * missing space breaks OSMESA functionality (so it's basically GLX)
          * Mikael: we need to build 3 different versions of ParaView (3 different backends)
            * OSMESA (no GPU + off-screen rendering) => not compatible with other stuff
            * EGL (off-screen GPU rendering, in theory supports everything)
              * this is the glorious future when X11 is dead and everybody uses Wayland
              * depends on libglvnd
            * GLX (interactive use via VNC, works with VirtuaGL)
            * which one do we use as a dependency for OpenFOAM?!
              * ComputeCanada uses GLX build as dep for OpenFOAM
            * also see [issue #10977](https://github.com/easybuilders/easybuild-easyconfigs/issue/10977)
            * need to figure out proper `versionsuffix`
        * use bfd linker for glibc ([PR #11331](https://github.com/easybuilders/easybuild-easyconfigs/pull/11331))
        * fix LAMMPS 3Mar2020 easyconfigs using `intel` toolchain on AMD CPUs by patching out hardcoded `-xHost` ([PR #11577](https://github.com/easybuilders/easybuild-easyconfigs/pull/11577))
      * *enhancements*
      * *new software*
        * NVHPC ([PR #11391](https://github.com/easybuilders/easybuild-easyconfigs/pull/11391))
      * *software updates*
        * Julia 1.5.2 ([PR #11522](https://github.com/easybuilders/easybuild-easyconfigs/pull/11522))

### 2020b update of common toolchains

* **status**:
  * candidate toolchains definitions are now ready
  * needs some more testing before setting them in stone
  * `2020b` toolchains will not be included in EasyBuild v4.3.1
  * aiming for EasyBuild v4.3.2 release in a couple of weeks that includes `foss/2020b` and `intel/2020b`
    * and maybe also `fosscuda/2020b`?
* base: [GCC 10.2 + binutils 2.35](https://github.com/easybuilders/easybuild-easyconfigs/pull/11056)
* `foss/2020b` ([PR #11489](https://github.com/easybuilders/easybuild-easyconfigs/pull/11489)):
  * see 
  * [OpenMPI 4.0.5](https://github.com/easybuilders/easybuild-easyconfigs/pull/11333) + [UCX 1.9.0](https://github.com/easybuilders/easybuild-easyconfigs/pull/11320)
    * not waiting for OpenMPI v4.1.0, still WIP (see https://github.com/open-mpi/ompi/milestone/59)
  * OpenBLAS 0.3.12 (updated from 0.3.9 in 2020a)
    * [OpenBLAS 0.3.11 was a buggy release](https://github.com/xianyi/OpenBLAS/releases/tag/v0.3.11) (failing test suite on Skylake X)
    * should we reach out to help with providing test systems to avoid bugs like this?
  * FFTW 3.3.8 (no updates)
  * compilation failures with ScaLAPACK 2.1.0 fixed with patch + switching to CMake-based installation (see [easyblocks PR #2205](https://github.com/easybuilders/easybuild-easyblocks/pull/2205))
* `intel/2020b` ([PR #11337](https://github.com/easybuilders/easybuild-easyconfigs/pull/11337)):
  * **compilers and `imkl` have been updated from "2020 update 3" to "2020 update 4" release since last conf call**
  * compilers: 2020 **update 4** (Oct 22st 2020)
  * MPI: 2019 update 8 (Jul 15th 2020)
  * MKL: 2020 **update 4** (Oct 21st 2020)
  * is GCC 10.x supported officially as base compiler?
    * reply from Kenneth's inside Intel contact:
      ```
      GCC 10.2:
      Since gcc 10.2 released on July 23, no past releases of 19.1 (like PSXE 2020 update 2) have been tested with it. Upcoming PSXE 2020 update 4 (compiler 19.1.3) is tested with gcc 10.2.  For 2021.1 Beta 09 was tested with gcc 10.2.
      We haven't seen major issues for gcc 10.2 vs 10.1 so it would be safe to assume that PSXE 2020 update 2 will work (it was tested against gcc 10.1).
      ```

      ```
      binutils 2.35:
      We haven’t tested any IL0 compiler against binutils 2.35 (released on July 24). We only do testing with binutils that come with OS we      support. The most recent binutils we tested are 2.34 coming with Ubuntu 20.04.
      So we cannot claim the compiler will work fine with binutils 2.35.
      ```
* various PRs have been merged adding easyconfigs with `GCCcore/10.2.0` as toolchain
* we're dropping the `versionsuffix` when using Python 3 as a dep (retain with Python 2)
* **TODO**:
  * **testing large applications on top of these candidate toolchain definitions!** (R, OpenFOAM, GROMACS, ...)

### Easyconfigs merge sprint

* merge sprint was held on Fri Oct 16th 2020
* goal was to close or merge oldest 100 PRs
* see https://hackmd.io/ZPMh4H-3SpuXWsHvNMmyNw
* end result:
  * merged ~35 old PRs
  * closed ~25 old PRs
  * plus more cleanup of old PRs after the sprint
  * significant reduction in total number of open PRs (~400 => ~330)
* should we plan another sprint like this?

### Ideas for next EasyBuild User Meeting

* see https://github.com/easybuilders/easybuild/wiki/6th-EasyBuild-User-Meeting
* ideas:
  * Jörg: workshop on building Singularity container images with EasyBuild

### Q&A

* Mikael: collapse `foss` and `fosscuda`?
  * getting rid of unnecessary duplicates (but there are not a lot of them)
  * compiler + BLAS/LAPACK subtoolchains could also help (also beyond `foss` & `fosscuda`)
    * effectively moves subtoolchains to diamond DAG
    * could help a lot with moving SciPy-bundle to a non-MPI subtoolchain
  * probably too late for `2020b`, start discussion with `2021a` in mind?
  * open issue with overview of what could be cleaned up if we make this effort
  * good topic to discuss in EasyBuild User Meeting?